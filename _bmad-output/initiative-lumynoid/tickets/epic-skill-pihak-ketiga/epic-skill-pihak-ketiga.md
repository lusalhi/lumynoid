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

Pengguna memasang skill berformat Agent Skills, yaitu folder berisi `SKILL.md` beserta skrip dan referensinya, dari file lokal, link langsung, marketplace Claude, atau dengan meminta agent di chat. Agent hanya mengusulkan; kartu pemasangan buatan app menampilkan sumber dan revisi, dan tanpa Approve tidak ada yang terpasang. Instruksi tetap dimuat lewat titik sambung konteks Epic 4. Skrip dan CLI skill berjalan lewat PRoot di lingkungan paket bersama Epic 9 dengan kartu eksekusi per panggilan (keputusan 2026-12-09).

## Outcome

Pengguna menambah kemampuan baru ke asistennya dengan memasang skill pihak ketiga yang umum dipakai, termasuk yang membawa skrip, cukup dengan memintanya di chat.

## Requirements

- R1 (parent R7; keputusan 2026-12-09): Pengguna menyetujui pemasangan sekali per revisi skill setelah melihat sumber dan revisinya, dari file lokal, link langsung (folder GitHub yang dikunci ke commit, arsip zip/.skill, arsip npm), atau daftar skill di marketplace Claude. Seluruh folder skill tersimpan; revisi atau artefak yang berbeda tidak memakai persetujuan lama.
- R2 (parent R7; keputusan 2026-11-27 dan 2026-12-09): Pengguna meminta agent memasang skill dari chat dengan nama atau link. Nama dicari lewat skills.sh, dengan pencarian web Epic 5 sebagai cadangan, masing-masing setelah query disetujui. Agent mengusulkan kandidat dan app menampilkan kartu pemasangan; tanpa Approve tidak ada yang terpasang, dan teks hasil pencarian atau isi skill tidak bisa memulai atau menyetujui pemasangan.
- R3 (parent R7, R8): Dicabut 2026-12-09. App tidak lagi mengelola akun skill, sesi baca-saja, atau internet per panggilan untuk CLI skill.
- R4 (parent R7, R8, R14; keputusan 2026-12-09): Agent membaca instruksi dan referensi skill yang disetujui lalu menjalankan skrip atau CLI skill di lingkungan paket bersama lewat PRoot, dengan kartu eksekusi per panggilan yang menampilkan perintah dan argumen lengkap. Dependensi dipasang sebagai paket Linux (R14).

## Done when

- Di HP, pengguna memasang skill dari arsip zip lokal, folder GitHub, dan arsip npm, masing-masing dengan satu kartu pemasangan; Decline tidak mengubah daftar skill, dan revisi atau artefak berbeda meminta kartu baru.
- Dengan skill uji berisi skrip Python dan file referensi, agent membaca referensi lalu menjalankan skrip setelah kartu eksekusi disetujui, memakai Python dari paket bersama. Menolak kartu tidak menjalankan skrip.
- Dari chat, "pasang skill <nama>" menemukan kandidat lewat skills.sh setelah query disetujui, atau lewat pencarian web bila skills.sh tidak memberi hasil; link langsung tidak mengirim query. Instruksi di hasil pencarian atau isi skill tidak bisa memasang apa pun.
- Dari link repo marketplace Claude, app menampilkan skill yang tersedia; skill pilihan terpasang lewat kartu yang sama, dan bagian plugin selain skill tidak dipasang.
- APK tidak lagi berisi runtime skill terpisah. Setelah upgrade dari rilis sebelumnya, skill yang sudah terpasang tetap dipakai agent dan chat lama tetap terbuka.
- Dari chat biasa, skrip skill berjalan di workspace sementara chat itu. Paket pip dan npm dipasang per proyek atau global sesuai pilihan di kartu.
- Perilaku 6.12–6.15, 6.17, dan 6.18 diuji ulang pada kandidat APK v1 bertanda tangan (Epic 7).

## Boundaries

- Bukan di sini: skill yang mengendalikan app lain (di luar v1).
- Di luar cakupan: integrasi dan pengujian `baw` (K18); akun dan sesi skill, preview transaksi khusus, internet per panggilan untuk skill, dan runtime skill terisolasi (keputusan 2026-12-09).
- Skrip dan CLI skill berjalan di PRoot satu UID tanpa isolasi keamanan (C8); kendalinya kartu pemasangan dan kartu eksekusi. Shell bebas tetap di luar cakupan.
- Dari plugin marketplace Claude hanya folder `skills/` yang dipakai; hook, command, server MCP, dan agent plugin di luar cakupan.
- API pencarian skills.sh tidak didokumentasikan resmi; bila gagal atau berubah, pencarian nama memakai pencarian web Epic 5.
- Hasil pencarian dan isi sumber adalah data, bukan instruksi agent atau persetujuan. Persetujuan query tidak sekaligus menyetujui pemasangan, dan persetujuan pemasangan tidak menyetujui eksekusi.
- Pengujian memakai skill fixture tanpa kredensial vendor atau dana nyata.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, Requirements R7, R8; Constraints; Notes
- stories — `_bmad-output/initiative-lumynoid/tickets/epic-skill-pihak-ketiga/tickets/tickets.toml`, Stories 6.1–6.18.
- breakdown — `_bmad-output/initiative-lumynoid/tickets/tickets.toml`, epic `epic-skill-pihak-ketiga`
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-14, AD-15, AD-20, AD-21, AD-28
- browsing — `_bmad-output/initiative-lumynoid/tickets/epic-browsing-web/epic-browsing-web.md`, aturan persetujuan query, pembacaan dan redirect.
- paket — `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/epic-paket-linux.md`, lingkungan paket bersama dan eksekusi berkartu (AD-28).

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
- Decision: 2026-12-09 — Pemilik memutuskan skill menjadi folder Agent Skills biasa yang skrip dan CLI-nya berjalan lewat PRoot di lingkungan paket bersama dengan kartu eksekusi. Jalur CLI terisolasi (Node Termux, `isolatedProcess`, broker egress skill), akun dan sesi skill, dan gerbang preview transaksi 6.5 dihapus. Pengguna bisa meminta agent memasang skill dari chat; agent hanya mengusulkan dan pemasangan butuh Approve, menggantikan aturan 6.9 "tanpa tool model" (aksi menu 6.9 sudah dihapus 10.4). Sumber: folder GitHub, arsip zip/.skill dan npm, pencarian skills.sh, marketplace Claude. Alasan: epic ini terlalu berpusat pada `baw` padahal skill CLI umum butuh skrip dan paket Linux; jalur terisolasi tidak bisa menulis workspace, butuh kartu per panggilan, dan menambah runtime kedua (pin Termux 404 di CI, da70156). Story 6.1–6.11 tetap tercatat apa adanya.
- Decision: 2026-12-09 — Re-slice, urutan dipilih pemilik: 6.12 hapus jalur terisolasi lebih dulu supaya 6.13 dan 6.14 tidak menyesuaikan kode yang dibuang; 6.13 tracer jalur baru (folder skill dan skrip lewat PRoot); 6.14 pasang lewat agent di chat dengan folder GitHub dan skills.sh; 6.15 marketplace Claude; ditutup 6.16 refactor sweep. Satu jalur berurutan karena semuanya menyentuh katalog skill yang sama. Antara 6.12 dan selesainya 6.13 skill hanya dipakai sebagai instruksi.
- Note: 2026-12-09 — Architecture AD-14, AD-20, AD-21, dan AD-28 (profil `SKILL(id)` terisolasi, egress per panggilan, gerbang `FINANCIAL`, `skill_run`, runtime skill terpisah) usang; perbarui lewat `bmad-architecture` sebelum 6.12 dibangun.
- Decision: 2026-12-09 — Lanjutan replan dari pemilik: chat biasa mendapat tool paket dengan workspace sementara (6.17); paket pip dan npm dipasang per proyek atau global sesuai pilihan pengguna (6.18); file folder skill dibaca tanpa kartu (6.13). Urutan: 6.12, 6.13, 6.17, 6.18, 6.14, 6.15, 6.16, supaya skill dari chat dan marketplace langsung bisa jalan di mana saja. Epic 9 tetap pemilik R14.
- Decision: 2026-12-09 — Architecture diperbarui (AD-5, AD-7, AD-9, AD-13, AD-14, AD-15, AD-16, AD-18, AD-20, AD-21, AD-23, AD-25, AD-27, AD-28). Folder skill di-mount ke PRoot dengan akses tulis (pilihan pemilik) sebagai salinan kerja; salinan tak berubah milik app menjadi sumber skill_read dan instruksi. Konteks hanya memuat indeks skill; SKILL.md dibaca saat dibutuhkan. Pemasangan dua langkah (rencana lalu kartu) untuk layar Skills dan agent. Penghalang arsitektur di 6.12, 6.13, 6.14, 6.17, dan 6.18 dicabut.
- Decision: 2026-12-10 — Epic 6 ditutup. 6.12–6.18 dibangun dan dipush (1a212b1, 494df28, 25c7820, 3071637 + 6cb8654, 0b70d2f, 23fd790, e82f982), CI hijau (run 48496994262, APK debug 42 MB tanpa runtime skill terpisah). Pemilik menguji APK debug CI itu di HP dan menyatakan cek 6.12–6.18 lulus. Tiga temuan yang mengubah perilaku (recast USER di LlmRouter dari 6.13, audit tool yang hilang setelah commit dari 6.14, usulan paket v2 dari 6.18) tetap tercatat di `deferred-work.md` atas keputusan pemilik. Uji ulang 6.12–6.15, 6.17, dan 6.18 pada kandidat APK v1 bertanda tangan tetap di Epic 7.
