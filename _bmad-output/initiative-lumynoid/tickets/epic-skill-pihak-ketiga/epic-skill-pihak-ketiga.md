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
risk: high
---

# Pengguna memasang skill pihak ketiga

## Description

Pengguna memasang skill berformat Agent Skills (`SKILL.md`). Instruksinya dimuat lewat titik sambung konteks epic-hemat-kuota. Epic ini memakai siklus hidup userland dari epic-agent-shell dan membuktikan perlindungan data serta jaringan sebelum menjalankan CLI skill. Binance Agentic Wallet (`baw`) tetap skill acuan.

## Outcome

Pengguna menambah kemampuan baru ke asistennya dengan memasang skill pihak ketiga, dan aksi keuangan tetap di bawah kendalinya.

## Requirements

- R1 (parent R7): Pengguna memasang skill pihak ketiga berformat Agent Skills (`SKILL.md`) dari app dan agent memakai versi yang disetujui. Untuk `baw`, penguji dewasa yang memenuhi syarat menyetujui pemasangan revisi sekali, melakukan pairing, lalu dapat menjalankan operasi baca-saja yang diizinkan tanpa persetujuan ulang selama sesi valid.
- R2 (parent R7; keputusan 2026-11-27): Pengguna bisa meminta instalasi dari chat cukup dengan nama skill. Lumynoid mencari kandidat lewat web, menampilkan sumber dan versi yang bisa diperiksa, lalu memasang hanya pilihan yang pengguna setujui. Link langsung tetap bisa dipakai tanpa pencarian nama.
- R3 (parent R7, R8; keputusan 2026-11-27): Pengguna dapat menyetujui akses internet publik tanpa daftar host untuk satu eksekusi CLI skill. Izin tidak membuka akses tambahan ke workspace atau kredensial dan tidak berlaku untuk panggilan berikutnya.

## Done when

- Dari layar app, pengguna memasang skill yang versinya ditampilkan di kartu app. Agent memakai instruksi yang disetujui; di bawah tekanan konteks, instruksi utuh atau tugas gagal sebelum request ke model. Agen tidak dapat memasang skill sendiri.
- Dari chat, permintaan instalasi dengan nama saja menemukan sumber melalui pencarian web yang disetujui. Jika ada beberapa kandidat yang masuk akal, pengguna memilih sumber; jika tidak ada sumber yang bisa diverifikasi atau dependensi tidak didukung, app tidak memasang dan menjelaskan alasannya. Link langsung melewati pencarian, bukan kartu instalasi.
- Di HP target, CLI offline tanpa izin. Setelah satu kartu disetujui, panggilan bisa menjangkau beberapa tujuan publik tanpa kartu tambahan, tetapi tetap tidak bisa menjangkau jaringan lokal atau membuka data privat app, workspace, dan kredensial. Hanya file yang dipilih pada kartu tersedia sebagai salinan baca-saja. Panggilan berikutnya kembali offline tanpa izin baru.
- Di HP, penguji dewasa yang memenuhi syarat menyetujui pemasangan revisi `baw` sekali, melakukan pairing sekali, lalu menjalankan dua operasi baca-saja yang diizinkan tanpa dialog ulang selama sesi valid. Pemasangan tidak wajib offline. Dengan data dummy, buktikan jalur berwenang bisa menyimpan dan membaca sesi tetapi skill lain tidak bisa membacanya; data sesi tidak muncul di log atau konteks model.
- Pada uji terkontrol tanpa dana nyata, aksi keuangan berhenti di preview. Tanpa preview yang cocok dalam tugas yang sama atau setelah **Decline**, **execute** tidak berjalan; dengan preview yang cocok dan kartu app disetujui, hanya argumen yang disetujui diteruskan.
- APK bertanda tangan dari GitHub Releases lolos uji instalasi dan penggunaan skill di HP. Catat tag, digest, signer, perangkat, dan hasil.

## Boundaries

- Bukan di sini: skill yang mengendalikan app lain (di luar v1).
- Tidak perlu katalog pencarian khusus. Hasil pencarian dan isi sumber belum menjadi instruksi agent atau izin menjalankan skrip. Persetujuan pencarian tidak sekaligus menyetujui instalasi atau akses CLI.
- Touch point milik epic ini: Binance Agentic Wallet (`baw` + `SKILL.md`).
- Sebelum membuka eksekusi CLI pihak ketiga, buktikan batas akses ke data privat, kredensial skill lain, workspace, dan jaringan di HP sesuai AD-15, AD-20, dan AD-21.
- AD-20/21: CLI hanya lewat profil skill dan kebijakan argumen; jaringan tertutup secara default. Jangan membuka shell bebas atau memakai bind mount PRoot dan dialog saja sebagai bukti isolasi.
- Jalur yang memakai kredensial skill tetap terbatas pada operasi dan tujuan yang diatur kebijakan skill, terpisah dari mode internet umum. Gerbang aksi keuangan tetap berlaku.
- Pengujian aksi keuangan memakai fixture tanpa dana nyata. Pairing vendor dilakukan terpisah oleh penguji dewasa yang memenuhi syarat; jangan meminta atau mencatat materi autentikasi.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, Requirements R7, R8; Constraints; Notes
- stories — `_bmad-output/initiative-lumynoid/tickets/epic-skill-pihak-ketiga/tickets/tickets.toml`, Stories 6.1–6.10.
- breakdown — `_bmad-output/initiative-lumynoid/tickets/tickets.toml`, epic `epic-skill-pihak-ketiga`
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-14, AD-15, AD-20, AD-21; Deferred (SkillPolicy baw)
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
