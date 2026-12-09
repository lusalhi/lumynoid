---
type: epic
title: "Instalasi paket Linux dari chat"
parent: initiative-lumynoid
covers: [R14]
sources:
  - _bmad-output/initiative-lumynoid/initiative-lumynoid.md
companions:
  - _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
after: []
refined: true
status: done
risk: high
---

# Instalasi paket Linux dari chat

## Description

Dari chat proyek, pengguna meminta paket Linux arm64 yang kompatibel untuk lingkungan glibc. Lumy menampilkan nama paket, versi, sumber, lingkungan, dan proyek tujuan. Setelah disetujui, app mengunduh dan memverifikasi paket serta dependensinya, lalu memasangnya sekali di satu lingkungan glibc bersama dan menjalankannya dari chat proyek mana pun. Pengguna juga bisa menghapus paket dari chat. Python, Go, Git, dan FFmpeg memakai alur yang sama: tidak perlu skill, bundel APK, paket bawaan app, atau tool instalasi khusus per paket.

## Outcome

Pengguna memasang paket sekali lalu memakainya di semua proyek tanpa memakai terminal atau mengubah sistem Android.

## Requirements

- R1 (parent R14): Dari chat proyek, pengguna menyetujui paket, versi, sumber, dan lingkungan sebelum Lumy memasang paket Linux arm64 yang kompatibel beserta dependensinya, atau menghapus paket terpasang. App mendukung repositori glibc tanpa paket bawaan app, skill, bundel per paket, atau tool khusus per paket.
- R2 (parent R14): Lumy menjalankan CLI yang terpasang dan menampilkan output serta statusnya. Paket dipasang sekali di satu lingkungan bersama: tetap tersedia setelah app dibuka ulang, langsung bisa dipakai di semua proyek, dan tidak terhapus saat proyek dihapus. Kegagalan instalasi atau penghapusan tidak merusak paket yang sudah ada.

## Done when

- Di satu APK target SDK 37 pada HP arm64 tanpa root, uji dari chat proyek pada lingkungan glibc. Kartu menunjukkan paket, versi, sumber, dan lingkungan; **Batal** tidak mengunduh atau memasang paket. Setelah persetujuan, jalankan skrip shell dengan pipa atau proses anak, CLI Node dan Python, program Go yang dikompilasi di proyek, dan satu binary Linux yang ditautkan dinamis ke libc target. Tunjukkan input, output, kode keluar, dan hasil di workspace. APK tidak membawa Node, npm, atau paket bawaan lain; paket tidak tersedia sebelum pemasangan.
- Melalui jalur yang sama, pengguna memasang paket lain yang tidak didukung lewat kode khusus. Jika paket tidak tersedia atau tidak kompatibel, app menjelaskan kegagalannya tanpa menandai paket sebagai terpasang. Instalasi yang gagal tidak merusak paket yang sudah ada.
- Paket yang dipasang dari proyek A langsung dapat dijalankan dari chat proyek B tanpa unduh ulang, juga setelah app dibuka ulang. Menghapus proyek A tidak menghapus paket. Menghapus paket dari chat membuatnya hilang dari semua proyek tanpa merusak paket lain.
- Unduhan dan pemasangan paket butuh persetujuan install. Eksekusi berjalan di workspace aktif lewat PRoot satu UID tanpa batas isolasi keamanan terhadap data privat app, workspace lain, atau jaringan (keputusan 2026-12-06); lingkungan paket dipakai bersama semua proyek (keputusan 2026-12-08).
- Ulangi matriks glibc pada kandidat APK bertanda tangan dari GitHub Releases. Catat versi, digest, perangkat, lingkungan yang diuji, dan hasil per cek. Bukti 9.7 diperlukan sebelum Rilis Publik v1; perilaku 9.9–9.11 diuji ulang pada kandidat v1 (Epic 7).

## Boundaries

- Dukung repositori distro arm64 glibc (Debian stable, dikonfirmasi spike 9.1). Rootfs Alpine dihapus (9.8). App tidak membawa paket bawaan (9.11); Runtime Node skill Epic 6 dihapus (keputusan 2026-12-09); skrip dan CLI skill memakai paket dari lingkungan bersama ini. Satu versi per paket untuk semua proyek; versi berbeda per proyek di luar cakupan. Penghapusan paket hanya lewat chat, tanpa layar Settings. Batasnya kompatibilitas paket, ABI, dan sumber yang didukung, bukan daftar paket pilihan Lumy. Tidak menjanjikan binary lintas OS atau arsitektur, program yang butuh root atau driver, shell bebas, atau instalasi dari URL skrip sembarang. Satu APK; tidak perlu terminal manual, VPS, atau APK pendamping.
- Operasi bawaan Epic 2 (npm terpin dan formatter) dihapus oleh 9.11, bukan dipindah. Epic 8 tetap memiliki identitas dan siklus hidup proyek; penghapusan proyek tidak lagi membersihkan paket. Epic 9 memiliki paket Linux yang dipasang sesuai kebutuhan dan jalur pemakaiannya. Epic 6 tetap memiliki instalasi dan eksekusi skill; fitur ini tidak membutuhkan skill.
- Runtime memakai PRoot satu UID dari Epic 2 tanpa isolasi keamanan. Workspace tetap per proyek; lingkungan paket bersama.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, R14, R8, C7, C8
- breakdown — `_bmad-output/initiative-lumynoid/tickets/tickets.toml`, Epic 9
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-7, AD-14, AD-15, AD-20, AD-27, AD-28 (lingkungan paket bersama). Implementasi batas runtime proyek ditentukan dari bukti 9.1; izin internet CLI skill tidak berlaku untuk paket proyek.
- runtime — `_bmad-output/initiative-lumynoid/tickets/epic-skill-pihak-ketiga/tickets/tickets.toml`, spike 6.2
- release — `docs/release.md#6-cut-a-release`
- stories — `_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/tickets.toml`, Stories 9.1–9.12.

## Notes

- Decision: 2026-11-27 — Pengguna menempatkan instalasi paket Linux umum di Epic 9. Python dan Go adalah uji penerimaan, bukan daftar paket yang diizinkan. Epic 9 tidak menjadi prasyarat rilis publik Epic 7.
- Decision: 2026-11-27 — 9.1 adalah tracer diagnostik di HP, dari persetujuan unduhan sampai satu paket Alpine bekerja di workspace terisolasi. Pakai bukti spike 6.2, tetapi cek akses tulis dan isolasi proyek sendiri. 9.2–9.4 membawa alur itu ke chat produk; 9.5 menutup persistensi lintas chat dan penghapusan.
- Decision: 2026-12-04 — K14 mengganti batas Alpine-saja dan keputusan bahwa Epic 9 tidak menghalangi v1. 9.1 tetap tracer pertama dan harus membuktikan kedua lingkungan pada HP; 9.2–9.5 memakai satu alur produk untuk keduanya. 9.7 menyerahkan bukti kandidat bertanda tangan sebelum Rilis Publik, tanpa menunggu APK Epic 6. Pemilihan lingkungan glibc dan batas eksekusinya tetap keputusan teknis 9.1.
- Decision: 2026-12-06 — Pemilik memutuskan isolasi keamanan tidak diperlukan karena terlalu rumit. Eksekusi paket memakai PRoot satu UID; syarat penolakan akses data privat app, kredensial, workspace tetangga, dan egress dihapus dari 9.1, 9.4, dan 9.7. Persetujuan install, verifikasi artefak, pemisahan paket per proyek, dan penghentian proses anak tetap berlaku. Menggantikan syarat isolasi di keputusan 2026-11-27.
- Decision: 2026-12-06 — K19 menggantikan K14: paket pengguna hanya glibc arm64 (Debian stable); musl tidak lagi menjadi lingkungan paket. Alasan: satu lingkungan menyederhanakan 9.1–9.7; Debian slim arm64 terukur sekitar 30 MB terkompresi. Rootfs Alpine Epic 2 tetap untuk tool bawaan tanpa migrasi. Menggantikan sisi musl pada keputusan 2026-12-04; persetujuan install, verifikasi, pemisahan per proyek, dan PRoot satu UID tidak berubah.
- Decision: 2026-12-07 — Pemilik memutuskan Alpine dihapus sebelum kandidat 9.7: operasi bawaan Epic 2 (Node, npm, formatter) pindah ke lingkungan glibc Debian milik Epic 9 lewat story 9.8, dan rootfs Alpine dihapus dari app, build, rilis, dan cek. Menggantikan batas "tanpa migrasi" pada K19; requirement R1 dan R2 tidak berubah. Node 22 dan npm yang dipin dipertahankan, Node tidak tersalin ke tiap akar paket proyek, dan instalasi lama menghapus Alpine saat pembaruan. Skill runtime Epic 6 tetap di luar cakupan.
- Decision: 2026-12-07 — Epic 9 ditutup: pemilik melaporkan cek HP pada `v0.5.0` aman. Rincian per cek tidak dicatat; matriks CLI diulang pada kandidat v1 (Epic 7).
- Decision: 2026-12-08 — Pemilik memutuskan app tidak membawa paket bawaan dan paket dipasang di satu lingkungan bersama untuk semua proyek. Hapus proyek tidak menghapus paket; paket dihapus lewat tool chat berkartu persetujuan; instalasi per proyek lama dibuang saat pembaruan, pengguna memasang ulang. Alasan: agent tidak bisa memakai Node 22 bawaan sehingga memasang Node kedua dari Debian (~493 MB), dan paket per proyek memaksa unduh ulang. Menggantikan pemisahan per proyek (2026-11-27, 2026-12-06) dan 'Node 22 dan npm yang dipin dipertahankan' (2026-12-07). Epic dibuka lagi; 9.1–9.8 tidak diubah.
- Decision: 2026-12-08 — Re-slice: tracer 9.9 (lingkungan bersama, risiko terbesar: migrasi dan kunci lintas proyek), lalu 9.10 (hapus paket) dan 9.11 (tanpa paket bawaan), ditutup 9.12 refactor sweep. Satu jalur berurutan karena ketiganya menyentuh `:userland` yang sama.
- Decision: 2026-12-08 — Architecture diperbarui: AD-28 baru (satu lingkungan paket, kunci mutasi, rencana basi ditolak, hapus paket `DESTRUCTIVE`); AD-5, AD-20, AD-25, AD-27 diselaraskan. 9.9–9.11 dibangun dalam batas AD-28.
- Decision: 2026-12-09 — Epic 9 ditutup lagi. 9.9–9.12 dibangun dan dipush (c14667c, 042a7c6, e1db891, c6dcdab; perbaikan da70156 mirror Termux dan a7243c7 cek ruang kosong saat hapus paket), CI hijau. Pemilik menguji APK debug CI (run 48223104394) di HP: jq dipasang di proyek A lalu jalan dari proyek B tanpa unduh ulang, juga setelah app dibuka ulang dan setelah proyek lain dihapus; penghapusan paket dari chat menampilkan paket, dependensi yang ikut terhapus, dan ruang yang dibebaskan; nodejs dari Debian menjalankan skrip Node. Cek chat npm lama dilewati karena tidak ada. Uji ulang 9.9–9.11 pada kandidat bertanda tangan tetap di Epic 7.
- Decision: 2026-12-09 — Replan skill (Epic 6): skrip dan CLI skill kini berjalan di lingkungan paket bersama epic ini lewat eksekusi berkartu; runtime Node skill Epic 6 dihapus oleh 6.12. Perilaku 9.x tidak berubah.
- Decision: 2026-12-09 — R14 diperluas: chat biasa mendapat tool paket dengan workspace sementara, dan paket pip/npm dipasang per proyek atau global. Dibangun di Epic 6 (6.17, 6.18), bukan dengan membuka epic ini lagi.
