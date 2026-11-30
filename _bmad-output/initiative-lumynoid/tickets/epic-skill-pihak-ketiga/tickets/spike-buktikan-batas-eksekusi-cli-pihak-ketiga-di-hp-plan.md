---
title: 'Buktikan batas eksekusi CLI pihak ketiga di HP'
type: chore
ticket: 2
created: '2026-11-27'
status: done
risk: high
---

## Decision

**NO-GO untuk rilis dengan PRoot dalam UID Lumynoid.** Spike selesai karena kandidat yang diuji punya keputusan: PRoot satu APK tanpa emulator bisa menjalankan fixture; belum ada batas file dan kredensial yang memenuhi AD-15/AD-20 pada konfigurasi itu. Approval bukan batas keamanan. Tidak ada CLI pihak ketiga yang diaktifkan, dan hasil ini tidak meloloskan 6.4 atau 9.1.

## Verification

| Kandidat | Bukti | Batas bukti |
| --- | --- | --- |
| PRoot dua APK v0.3 | ASUS API 36: tujuh skenario sintetis cocok dengan receipt server, termasuk penolakan akses file dummy, baca-saja input, egress, dan penghentian proses | Paket terpisah memberi UID berbeda; bukan satu instal, bukan protokol CLI asli |
| Landlock satu APK | ASUS API 36: `ENOSYS` saat menanyakan ABI; uji berhenti sebelum aturan file diterapkan | Landlock tidak dapat dipakai oleh APK uji pada perangkat itu |
| RVVM satu APK | ASUS API 36: UID terisolasi, native runner ditolak baca/tulis file privat dummy, npm offline berhasil | Offline saja dan masih memakai emulator, jadi tidak memenuhi arah yang dipilih |
| PRoot satu APK, approval | ASUS API 36: fixture Node berjalan, socket langsung ditolak, scratch dibersihkan; server mencatat tepat satu request HTTPS yang dikirim app setelah izin (`ab28b92ffb5f4b5a8bb3f872017f1aaa`) | Satu endpoint tetap, bukan aplikasi CLI yang mengirim HTTPS sendiri; tidak menguji isolasi file atau kredensial |
| PRoot satu APK, transport | Redroid API 34: Node `fetch` dan WebSocket masing-masing menghasilkan satu receipt ke host uji berbeda; loopback dan alamat privat ditolak; run offline berikutnya menghasilkan nol koneksi dan receipt | Dua host uji yang dibatasi, bukan internet umum. Tidak ada hasil HP fisik, pengujian cancel/timeout aktif, atau eksekusi CLI acuan pada APK ini |

Digest APK, hasil ASUS, dan tautan laporan: [catatan Epic 6](../epic-skill-pihak-ketiga.md#notes). Hasil HP berasal dari laporan penguji; pasangan receipt yang tersedia dicocokkan dengan hasil tersebut. Riwayat eksperimen lokal sebelumnya dipertahankan sebagai `archived-6-2-diagnostic-history.markdown`.

## Credential boundary

- `KeystoreSecretStore` menyimpan ciphertext di file privat dan menggunakan kunci Android Keystore milik aplikasi. [Android Keystore](https://source.android.com/docs/security/features/keystore#keystore-domains) membedakan kunci aplikasi berdasarkan UID. Memindahkan broker ke proses lain dengan UID yang sama dan tidak mengirim rahasia lewat environment bukan bukti bahwa runtime tidak bisa mengakses file atau menggunakan kunci. Tidak ada kredensial nyata yang dicoba atau terpapar dalam spike.
- Inspeksi statis [paket acuan 1.12.0 yang dipin](https://registry.npmjs.org/@binance%2fagentic-wallet/1.12.0) menemukan pengelolaan sesi sendiri (`keytar` dan jalur cadangan file data), di samping `fetch` dan WebSocket. Broker TLS uji hanya meneruskan transport; ia tidak menggantikan penyimpanan sesi CLI. Paket tidak dijalankan.
- Jika satu APK tanpa emulator tetap wajib, integrasi terautentikasi yang layak dievaluasi adalah adaptor milik aplikasi dengan operasi terikat kebijakan dan antarmuka vendor yang didukung, tanpa menjalankan CLI tersebut. Ini alternatif produk, bukan kemampuan yang sudah dibuktikan atau disetujui. Jika CLI tetap harus dijalankan, cari batas OS yang memisahkan runner dan kredensial; hasil dua APK menunjukkan kandidat pemisahan UID, bukan izin mengganti kebijakan distribusi.

## Release gates

- **6.4:** belum siap. Butuh bukti pada HP bahwa kandidat produksi menjaga batas data/kredensial dan menerapkan izin egress publik per eksekusi, termasuk pencabutan saat selesai, batal, dan timeout. Jangan menjalankan CLI nyata atas dasar fixture yang lulus.
- **9.1:** belum siap. Pilih kandidat yang dapat diuji untuk workspace proyek aktif yang bisa ditulis dengan batas yang bisa ditegakkan terhadap workspace lain, data app, dan kredensial; buktinya tetap tanggung jawab 9.1.
