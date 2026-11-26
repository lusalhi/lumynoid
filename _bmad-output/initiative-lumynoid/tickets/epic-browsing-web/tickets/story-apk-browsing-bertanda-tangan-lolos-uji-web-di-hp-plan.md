---
title: '5.6 — APK browsing bertanda tangan lolos uji web di HP'
type: chore
ticket: '6'
created: '2026-11-26'
status: blocked
blocked_at: release preparation
blocked_reason: 'Story 4.7 is blocked awaiting Epic 3 through 3.8 on main; the shared signed APK has not been accepted in 3.9/4.7. Resume after that acceptance.'
baseline_revision: 'ebc2f9fb5ae6611844c67515a1c24f18ba47584f'
route: oneshot
route_source: auto
risk: medium
review: ''
review_source: ''
lenses_ran: []
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Pemeriksaan fixture Epic 5 belum membuktikan bahwa DuckDuckGo HTML berfungsi dari app Android tanpa key pencarian atau backend alternatif. APK rilis browsing harus terpisah dari APK Epic 3/4.

**Approach:** Setelah pemilik menerima APK bersama di 3.9/4.7, rebase Epic 5 ke perubahan Epic 3 dan uji kandidat Android. Hanya setelah jalur default lulus, rilis dari tag `main` sesuai runbook dan minta pemilik mengulang alur yang sama pada APK bertanda tangan.

- Jika SearXNG dan Brave tidak dikonfigurasi dan pemilik menyetujui query pada kartu pencarian, DuckDuckGo HTML harus mengembalikan URL yang dibaca dan jawaban harus memakai fakta dari isi halaman. Ketuk sumber: dialog menampilkan URL lengkap; **Cancel** tidak membuka apa pun; ketuk ulang dan pilih **Open** untuk membuka URL yang sama.
- Pada fixture halaman panjang, model menerima kutipan berpenanda dan Log menyimpan teks yang ditangkap, termasuk bagian yang tidak dikirim ke model. Jika konten web meminta aksi berizin dan pengguna menolak kartu terkait, aksi tidak dijalankan.
- Setelah APK terbit, checksum dan signer harus cocok sebelum pengujian di HP. Bukti fixture atau backend opsional tidak menggantikan alur DuckDuckGo langsung pada kandidat dan APK rilis.

</frozen-after-approval>

## Implementation Notes

One-shot: story penerimaan rilis; tidak ada perubahan fitur yang direncanakan. Baseline di atas adalah commit pemeriksaan awal, bukan revisi kandidat rilis. `app/build.gradle.kts` masih memakai `v0.4.1` / `versionCode 7`; tentukan versi baru setelah tag bersama tersedia.

- Pemeriksaan prasyarat: 3.8 dan 3.9 masih `planned`; 4.7 `blocked` dan menunggu perubahan Epic 3 sampai 3.8 di `main`. 5.5 berstatus `built`. Jangan naikkan versi, membuat tag, atau menerbitkan APK browsing sebelum penerimaan 3.9/4.7 dan uji kandidat terpenuhi.

## Plan Change Log

## Review Triage Log

## Verification

1. Setelah 3.9/4.7 diterima, catat tag dan digest APK bersama serta pastikan tag itu tidak membawa browsing. Rebase Epic 5, lalu jalankan `./gradlew :app:testDebugUnitTest --tests '*WebBrowsingTest'`. Dengan perangkat terhubung, jalankan `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=dev.lusalhi.lumynoid.app.WebSourceConfirmationTest` untuk proyeksi/log dan dialog sumber pada fixture Android.
2. Ikuti [panduan uji Android](../../../../../README.md#browse-the-public-web-from-chat) pada kandidat. Gunakan model chat yang mendukung tools; kosongkan konfigurasi pencarian tambahan. Pilih pertanyaan dengan fakta yang bisa dicek di isi halaman, bukan hanya di snippet. Cocokkan URL yang dibaca, URL sumber penuh di dialog, efek **Cancel** dan tujuan **Open**. Jika DuckDuckGo gagal atau memberi bot challenge, catat langkah dan pesan yang terlihat; hentikan rilis dan bawa bukti ke pemilik sebelum memilih pengganti.
3. Setelah kandidat lulus, ikuti [runbook rilis](../../../../../docs/release.md#6-cut-a-release): naikkan versi di `app/build.gradle.kts`, merge melalui PR, tag commit `main`, dan minta pemilik menyetujui environment `release`. Unduh APK dan `SHA256SUMS` dari GitHub Releases; cocokkan SHA-256 dan verifikasi dengan `apksigner verify --print-certs` terhadap fingerprint di `config/release-cert-sha256.txt`.
4. Pemilik memasang APK unduhan dan mengulang langkah 2. Catat untuk masing-masing APK: revisi penuh, tag jika ada, `versionName`, `versionCode`, SHA-256 APK, fingerprint signer untuk rilis, perangkat dan versi Android, query, URL yang dibaca, serta hasil tiap langkah. Jangan catat kredensial. Status `done` hanya setelah hasil kandidat dan APK rilis tercatat lulus.

### Bukti awal

- `./gradlew :app:testDebugUnitTest --tests '*WebBrowsingTest'` lulus pada revisi baseline. Ini mencakup kutipan halaman panjang, keluaran lengkap di log, dan penolakan aksi yang diminta konten web; bukan pemeriksaan kandidat setelah rebase.
- `adb devices -l` tidak menemukan perangkat. Instrumentasi Android, alur langsung DuckDuckGo tanpa key, verifikasi APK bertanda tangan, dan uji pemilik di HP belum dijalankan.
