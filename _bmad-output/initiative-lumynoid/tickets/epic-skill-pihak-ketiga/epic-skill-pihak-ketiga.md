---
type: epic
title: "Pengguna memasang skill pihak ketiga"
parent: initiative-lumynoid
covers: [R7, R8]
sources:
  - _bmad-output/initiative-lumynoid/initiative-lumynoid.md
companions:
  - _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
after: []
refined: true
status: done
risk: high
---

# Pengguna memasang skill pihak ketiga

## Description

Pengguna memasang skill berformat Agent Skills (`SKILL.md`) dan memakainya tanpa mengulang persetujuan untuk operasi yang sudah tercakup dalam izin. Instruksi tetap dimuat lewat titik sambung konteks Epic 4, dan CLI tetap memakai batas eksekusi yang terbukti di HP.

## Outcome

Pengguna menambah kemampuan baru ke asistennya dengan memasang skill pihak ketiga, dan aksi keuangan tetap di bawah kendalinya.

## Requirements

- R1 (parent R7; K17): Pengguna menyetujui pemasangan sekali per revisi skill yang didukung setelah melihat sumber, versi, dan izin. Pemasangan boleh memakai sumber lokal atau unduhan online. Operasi lokal yang diizinkan berjalan tanpa dialog ulang; skill yang tidak butuh akun tidak meminta pairing.
- R2 (parent R7; keputusan 2026-11-27): Pengguna bisa meminta instalasi dari chat cukup dengan nama skill. Lumynoid mencari kandidat lewat web, menampilkan sumber dan versi yang bisa diperiksa, lalu memasang hanya pilihan yang pengguna setujui. Link langsung tetap bisa dipakai tanpa pencarian nama.
- R3 (parent R7, R8; K17): Pengguna yang menghubungkan akun skill menyetujui operasi baca-saja dan tujuan layanan sekali untuk sesi yang valid, bukan setiap pemakaian. Akses yang lebih luas perlu persetujuan baru atau ditolak bila tidak didukung. Internet publik tanpa daftar host tetap memerlukan persetujuan per eksekusi; izin itu tidak menambah akses ke workspace atau kredensial.

## Done when

- Di HP, pengguna memasang skill lokal dan mengunduh satu revisi skill CLI dari sumber online yang didukung, masing-masing dengan satu kartu pemasangan. Revisi atau artefak yang berbeda tidak memakai persetujuan lama. Operasi lokal yang sudah diizinkan berjalan berulang tanpa akun atau dialog tambahan. Agen tidak bisa memasang sendiri; instruksi yang disetujui tetap utuh atau tugas gagal sebelum request ke model.
- Dari chat, permintaan instalasi dengan nama saja menemukan sumber melalui pencarian web yang disetujui. Jika ada beberapa kandidat yang masuk akal, pengguna memilih sumber; jika tidak ada sumber yang bisa diverifikasi atau dependensi tidak didukung, app tidak memasang dan menjelaskan alasannya. Link langsung melewati pencarian, bukan kartu instalasi.
- Di HP, akses internet publik tanpa daftar host hanya bekerja untuk panggilan CLI yang disetujui. Koneksi ke jaringan lokal, data privat app, workspace, dan kredensial tetap ditolak; hanya salinan baca-saja file yang dipilih untuk panggilan itu tersedia. Akses di luar izin tidak berjalan tanpa persetujuan yang sesuai, termasuk pengiriman file pengguna dan aksi merusak.
- Dengan skill uji non-wallet, hubungkan akun dummy sekali dan jalankan operasi baca-saja yang diizinkan di dua tugas tanpa dialog ulang. Uji bahwa revisi atau tujuan berbeda, operasi di luar izin, atau sesi yang habis atau dicabut tidak bisa memakai izin lama. Buktikan di HP bahwa jalur berwenang bisa membaca sesi dummy, skill lain tidak bisa, dan data sesi tidak muncul di log atau konteks model.
- Pada uji terkontrol tanpa dana nyata, aksi keuangan berhenti di preview. Tanpa preview yang cocok dalam tugas yang sama atau setelah **Decline**, **execute** tidak berjalan; dengan preview yang cocok dan kartu app disetujui, hanya argumen yang disetujui diteruskan.
- APK bertanda tangan dari GitHub Releases lolos uji instalasi dan penggunaan skill di HP. Catat tag, digest, signer, perangkat, dan hasil.

## Boundaries

- Bukan di sini: skill yang mengendalikan app lain (di luar v1).
- Tidak perlu katalog pencarian khusus. Hasil pencarian dan isi sumber belum menjadi instruksi agent atau izin menjalankan skrip. Persetujuan pencarian tidak sekaligus menyetujui instalasi atau akses CLI.
- Di luar cakupan: integrasi dan pengujian `baw`, baik online maupun offline (K18).
- Sebelum membuka eksekusi CLI pihak ketiga, buktikan batas akses ke data privat, kredensial skill lain, workspace, dan jaringan di HP sesuai AD-15, AD-20, dan AD-21.
- AD-20/21: Izin unduh hanya untuk pemasangan artefak yang disetujui, bukan izin jaringan saat skill berjalan. CLI publik tetap offline tanpa izin per panggilan. Jangan membuka shell bebas atau mengandalkan bind mount PRoot dan dialog saja sebagai bukti isolasi.
- Jalur akun terbatas pada operasi, tujuan, dan data baca-saja yang disetujui untuk skill itu; terpisah dari CLI internet umum. Izin baca-saja tidak mengizinkan unggahan, penghapusan, transaksi, atau perluasan cakupan. Cara eksekusi dan penyimpanan dinilai dari batas yang terbukti, bukan nama teknologinya.
- Pengujian akses akun, isolasi sesi, dan aksi keuangan memakai fixture tanpa kredensial vendor atau dana nyata.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, Requirements R7, R8; Constraints; Notes
- stories — `_bmad-output/initiative-lumynoid/tickets/epic-skill-pihak-ketiga/tickets/tickets.toml`, Stories 6.1–6.11.
- breakdown — `_bmad-output/initiative-lumynoid/tickets/tickets.toml`, epic `epic-skill-pihak-ketiga`
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-14, AD-15, AD-20, AD-21
- browsing — `_bmad-output/initiative-lumynoid/tickets/epic-browsing-web/epic-browsing-web.md`, aturan persetujuan query, pembacaan dan redirect.

## Notes

- Decision: 2026-11-21 — Epic 2 menyediakan PRoot untuk operasi coding yang ditentukan aplikasi. Pembuktian batas eksekusi CLI pihak ketiga menjadi prasyarat di epic ini sebelum memasang dan menjalankan skill.
- Decision: 2026-11-27 — 6.1 menjadi tracer: skill fixture instruksi-saja dari layar app sampai jawaban agent dan log, tanpa menjalankan kode pihak ketiga. 6.2 membuktikan isolasi yang belum lulus di 2.1; 6.4 dan jalur CLI sesudahnya tidak terbuka sebelum bukti itu tersedia.
- Decision: 2026-11-27 — 6.1–6.6 bisa dibangun tanpa Epic 3 atau 5. Epic 6 tidak ikut tag bersama 3.9/4.7.
- Decision: 2026-11-27 — 6.9 menerima nama atau link lewat chat; gunakan pencarian web Epic 5 untuk nama, tanpa katalog khusus. 6.9 menunggu implementasi browsing, bukan APK rilisnya. Penerimaan 6.8 tetap menunggu 4.7 dan tidak mendahului penerimaan browsing 5.6.
- Decision: 2026-11-27 — Pengguna menyetujui internet publik bagi CLI setelah konfirmasi; tidak ada persetujuan per host untuk panggilan itu. 6.2 membuktikan batas di HP, 6.4 memasangnya ke app, dan 6.8 mengulang uji pada APK rilis. Akses file, kredensial, serta aksi keuangan tidak ikut dilonggarkan.
- Decision: 2026-11-29 — Untuk kelanjutan spike 6.2, pemilik memilih satu APK PRoot tanpa emulator. Uji hanya program contoh yang dibundel, dengan dua persetujuan terpisah untuk eksekusi dan satu permintaan internet. Kartu eksekusi menyatakan bahwa PRoot satu UID bukan isolasi file. Ini perubahan kandidat diagnostik, bukan izin menjalankan paket sembarang, memakai kredensial, atau membuka 6.4 dan 9.1. Bukti ASUS sebelumnya tetap dipakai.
- Evidence: 6.2 — [APK uji PRoot](../../../../build/diagnostics/proot-approval/lumynoid-proot-approval.apk), arm64/target SDK 37, SHA-256 `9b676f56b0fc4008092fe84fa684e05a5fd42763703ffd025ed422b82e6319f8`. Redroid API 34 menguji tolak eksekusi, offline, izinkan internet, dan run baru offline; server mencatat `0/0/1/0` request.
- Evidence: 6.2 — ASUS `ASUS_AI2401_D` API 36 dengan APK yang sama: jalur setujui eksekusi + internet lulus. Program contoh jalan, socket langsung ditolak, folder sementara dibersihkan, dan server mencatat tepat satu receipt untuk run `ab28b92ffb5f4b5a8bb3f872017f1aaa`. Ini bukti satu endpoint HTTPS tetap, bukan bukti internet umum untuk CLI atau isolasi file dan kredensial. 6.4 dan 9.1 tetap tertahan.
- Evidence: 6.2 — [APK transport PRoot](../../../../build/diagnostics/proot-transport/lumynoid-proot-transport.apk), SHA-256 `f7bd9d7161a463478960a50746949a9ef28a1d06162080923263bf37c4459681`. Pada Redroid API 34, `fetch` dan WebSocket Node masing-masing mencapai satu host uji berbeda setelah izin; koneksi langsung, loopback aktif, dan alamat privat ditolak. Server mencatat nol request pada run offline berikutnya. Ini bukan bukti akses host publik bebas, kompatibilitas CLI acuan secara langsung, atau penerimaan APK transport di HP fisik.
- Decision: 2026-11-29 — **NO-GO untuk merilis CLI berkredensial atau tidak tepercaya lewat PRoot satu UID.** Persetujuan mengizinkan eksekusi dan egress, tetapi tidak memisahkan akses kredensial. Uji transport dua host tidak mengubah keputusan ini.
- Evidence: 6.2 — Kedua server uji transport berhenti pada batas waktu yang dijadwalkan. Log menyimpan receipt kontrol host dan Redroid, tanpa receipt tambahan yang dapat dipasangkan dengan laporan APK transport di ASUS. Hasil ASUS untuk APK persetujuan HTTPS sebelumnya tetap sah. Jangan ulangi tes itu atau gunakan link APK transport yang endpoint-nya sudah mati.
- Decision: 2026-11-30 — [Spike 6.2 selesai sebagai NO-GO](tickets/spike-buktikan-batas-eksekusi-cli-pihak-ketiga-di-hp-plan.md), bukan penerimaan runtime produk. 6.4 dan 9.1 menyimpan penghalang masing-masing, jadi status selesai 6.2 tidak membuka keduanya. Aturan kredensial, egress, dan isolasi proyek tidak berubah.
- Evidence: v0.8 — [Laporan penguji ASUS `ASUS_AI2401_D` API 36](../../../../build/diagnostics/android-combined-probe-v8/asus-api36-user-report.txt), APK arm64 SHA-256 `8fb12cd36f7597ae3af352a26368a3e201f8abf52f5316491e3eb46c5522493b`. Kedelapan skenario lulus. Node Android dalam `isolatedProcess` memasang paket npm lokal tanpa skrip, hanya membaca input pilihan, dan ditolak saat membuka socket langsung atau file privat, workspace, data skill, serta kredensial dummy. Satu persetujuan mencapai `example.com`, `www.iana.org`, dan WSS echo lewat broker app. Tujuan privat dan DNS campuran ditolak; perubahan perintah/input dan scope terautentikasi tidak mendapat izin umum. WSS ditutup saat selesai, batal, timeout, dan gagal. Decline, kedaluwarsa, dan run baru menghasilkan nol koneksi broker.
- Decision: 2026-12-01 — Probe v0.8 memenuhi prasyarat mulai 6.4 untuk kandidat satu APK dengan Node Android terisolasi dan broker egress app. Integrasikan dan ulangi penerimaan lewat `skill_run` di APK Lumynoid. Hasil fixture bukan persetujuan mengaktifkan CLI pihak ketiga: kompatibilitas CLI, operasi berkredensial nyata, dan egress di luar HTTPS GET/WSS echo belum dibuktikan. NO-GO PRoot satu UID dan penghalang workspace tulis 9.1 tetap berlaku.
- Decision: 2026-12-04 — Fokus 6.6 dimulai lewat spike 6.10: buktikan Node Linux Alpine/musl dan keyring native dengan data dummy pada satu APK offline dan dua runner terisolasi. 6.6 menunggu bukti itu; hasil parsial atau NO-GO tidak membuka pemasangan atau sesi vendor. 6.9, Epic 9, dan guard produksi tidak berubah.
- Decision: 2026-12-05 — Koreksi cakupan: 6.6 tetap menjadi syarat rilis. K15 hanya mencabut kewajiban pemasangan offline `baw`.
- Decision: 2026-12-05 — K16: satu persetujuan pemasangan dan satu pairing per sesi. Pairing mengikat izin ke operasi baca-saja dan tujuan vendor yang ditampilkan, tanpa dialog ulang untuk operasi tersebut. 6.6 wajib membuktikan isolasi sesi di HP. Spike 6.10 tetap tercatat sebagai riset kandidat, tetapi bukan prasyarat 6.6, 6.7, atau rilis. Izin internet umum dan konfirmasi aksi keuangan tidak berubah.
- Decision: 2026-12-05 — K17 memperluas alur tanpa dialog berulang ke semua skill Epic 6. 6.11 memakai installer dan jalur CLI 6.4 serta gerbang keuangan 6.5; 6.6 membuktikan alur bersama dengan `baw`, 6.9 memakai installer yang sama dari chat, dan 6.8 mengulang penerimaan di APK rilis. Bukti 6.1–6.5 dan status riset 6.10 tidak berubah.
- Architecture follow-through: Selaraskan AD-7, AD-20, dan AD-21 dengan K17: izin sesi yang terbatas bukan pilihan “selalu izinkan” untuk egress umum, dan unduhan oleh installer bukan izin menjalankan CLI. Gerbang umum dan isolasi tetap berlaku.
- Dropped: 2026-12-05 — Pemilik membatalkan Story 6.6 dan integrasi `baw`, bukan hanya syarat pemasangan offline (K18). Tidak ada pengganti vendor atau tiket baru.
- Decision: 2026-12-05 — 6.7 dan 6.8 tidak menunggu 6.6. 6.8 tetap menguji alur izin umum 6.11, akses jaringan 6.4, dan konfirmasi aksi keuangan 6.5. Status dan bukti riset 6.10 tidak diubah; riset itu bukan prasyarat.
- Architecture follow-through: K18 meniadakan pekerjaan `SkillPolicy` khusus `baw` yang masih disebut sebagai contoh dan Deferred; AD-15, AD-20, dan AD-21 tetap menjadi batas umum.
- Decision: 2026-12-06 — Epic 6 ikut tag gabungan Epic 3–6, menggantikan keputusan untuk mengecualikannya dari tag 3.9/4.7. Integrasikan dan uji skill pada kandidat sebelum tag; penerimaan 6.8 tetap menunggu hasil 4.7 dan 5.6, bukan tag baru. Matriks izin dan isolasi tidak berubah.
- Decision: 2026-12-06 — Pemilik menandai 6.8 done tanpa tag dan tanpa uji APK bertanda tangan di HP. Epic ditutup tanpa bukti penerimaan rilis.
