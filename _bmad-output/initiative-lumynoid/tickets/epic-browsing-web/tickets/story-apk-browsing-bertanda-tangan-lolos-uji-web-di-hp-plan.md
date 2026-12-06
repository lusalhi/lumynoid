---
title: '5.6 — APK browsing bertanda tangan lolos uji web di HP'
type: chore
ticket: '6'
created: '2026-11-26'
status: blocked
blocked_at: "2026-12-06"
blocked_reason: "Signed browsing acceptance awaits 4.7 on the same Epic 3–6 APK. Run the real keyless candidate check before the shared tag; no separate tag."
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

**Problem:** Bukti 5.1 dan fixture belum membuktikan bahwa browsing default Automatic tanpa key bekerja pada kandidat gabungan dan APK rilis Epic 3–6.

**Approach:** Uji kandidat Android gabungan sebelum tag 4.7 tanpa menunggu hasil uji rilis. Setelah 4.7 lulus, pemilik mengulang alur browsing di HP pada APK bertanda tangan dengan digest yang sama. Tidak ada tag terpisah untuk browsing.

- Jika backend opsional dan key pencarian tidak dikonfigurasi, setelah pemilik menyetujui query pada kartu pencarian, mode Automatic mengembalikan URL yang dibaca dan jawaban memakai fakta dari isi halaman. Ketuk sumber: dialog menampilkan URL lengkap; **Cancel** tidak membuka apa pun; ketuk ulang dan pilih **Open** untuk membuka URL yang sama.
- Pada fixture halaman panjang, model menerima kutipan berpenanda dan Log menyimpan teks yang ditangkap, termasuk bagian yang tidak dikirim ke model. Jika konten web meminta aksi berizin dan pengguna menolak kartu terkait, aksi tidak dijalankan.
- Setelah APK gabungan terbit, checksum dan signer harus cocok sebelum pengujian di HP. Bukti fixture atau backend opsional tidak menggantikan alur Automatic tanpa key pada kandidat dan APK rilis.

</frozen-after-approval>

## Implementation Notes

One-shot: story penerimaan rilis; tidak ada perubahan fitur atau versi tersendiri. Baseline di atas adalah commit pemeriksaan awal, bukan revisi kandidat gabungan.

- Integrasikan 5.5 dengan perubahan Epic 3, 4, dan 6 sebelum menguji kandidat. Serahkan hasil default tanpa key ke 4.7 sebelum tag; jangan tunggu penerimaan APK bertanda tangan untuk menguji kandidat.

## Plan Change Log

- 2026-12-06 — Pemilik menyetujui satu rilis Epic 3–6. Uji sebelum tag dan penerimaan APK bertanda tangan tetap wajib; hanya tag browsing terpisah yang ditiadakan.

## Review Triage Log

## Verification

1. Pada kandidat gabungan, jalankan `./gradlew :app:testDebugUnitTest --tests '*WebBrowsingTest'`. Dengan perangkat terhubung, jalankan `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=dev.lusalhi.lumynoid.app.WebSourceConfirmationTest` untuk proyeksi/log dan dialog sumber pada fixture Android.
2. Ikuti [panduan uji Android](../../../../../README.md#browse-the-public-web-from-chat) pada kandidat. Gunakan model chat yang mendukung tools, DNS bawaan, dan mode Automatic tanpa konfigurasi pencarian tambahan. Pilih pertanyaan yang membutuhkan fakta dari isi halaman, bukan hanya snippet. Cocokkan URL yang dibaca, URL lengkap di dialog, efek **Cancel**, dan tujuan **Open**. Bila default gagal, catat langkah dan pesan yang terlihat; tahan tag gabungan dan bawa bukti ke pemilik sebelum memilih pengganti.
3. Setelah kandidat lulus, serahkan hasilnya ke 4.7 untuk tag gabungan. Setelah penerimaan 4.7 lulus, unduh APK dan `SHA256SUMS` dari GitHub Releases. Cocokkan SHA-256 dengan catatan 4.7 dan verifikasi dengan `apksigner verify --print-certs` terhadap fingerprint di `config/release-cert-sha256.txt`.
4. Pemilik memasang APK gabungan yang sudah diverifikasi dan mengulang langkah 2. Catat untuk masing-masing APK: revisi penuh, tag jika ada, `versionName`, `versionCode`, SHA-256 APK, fingerprint signer untuk rilis, perangkat dan versi Android, query, URL yang dibaca, serta hasil tiap langkah. Jangan catat kredensial. Status `done` hanya setelah hasil kandidat dan APK rilis tercatat lulus.

### Bukti awal

- `./gradlew :app:testDebugUnitTest --tests '*WebBrowsingTest'` lulus pada revisi baseline. Ini mencakup kutipan halaman panjang, keluaran lengkap di log, dan penolakan aksi yang diminta konten web; bukan pemeriksaan kandidat setelah rebase.
- `adb devices -l` tidak menemukan perangkat. Instrumentasi Android, alur langsung DuckDuckGo tanpa key, verifikasi APK bertanda tangan, dan uji pemilik di HP belum dijalankan.
