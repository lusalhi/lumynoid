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
refined: false
risk: high
---

# Instalasi paket Linux dari chat

## Description

Dari chat proyek, pengguna meminta paket Linux yang kompatibel. Lumy menampilkan nama paket, versi, sumber, dan proyek tujuan. Setelah disetujui, app mengunduh dan memverifikasi paket serta dependensinya, lalu memasangnya di lingkungan Linux proyek. Python, Go, Git, dan FFmpeg memakai alur yang sama: tidak perlu skill, bundel APK, atau tool instalasi khusus per paket.

## Outcome

Pengguna memperluas kemampuan Lumy di satu proyek sesuai kebutuhan tanpa memakai terminal atau mengubah sistem Android.

## Done when

- Di HP arm64 dengan APK target SDK 37, pengguna meminta Python dan Go dari chat yang sama. Kartu app menunjukkan paket, versi, sumber, dan proyek; **Batal** tidak mengunduh atau memasang paket. Setelah persetujuan, Lumy menjalankan skrip Python dan mengompilasi serta menjalankan program Go. Paket tidak tersedia di APK sebelum instalasi.
- Melalui jalur yang sama, pengguna memasang paket lain yang tidak didukung lewat kode khusus. Jika paket tidak tersedia atau tidak kompatibel, app menjelaskan kegagalannya tanpa menandai paket sebagai terpasang. Instalasi yang gagal tidak merusak paket yang sudah ada.
- Setelah app dibuka ulang, chat lain di proyek yang sama dapat memakai paket; proyek lain tidak mendapatkannya. Menghapus proyek membersihkan paketnya tanpa memengaruhi proyek lain.
- Di HP, eksekusi paket dapat memakai workspace aktif tetapi tidak data privat app, kredensial, atau workspace proyek lain. Unduhan butuh persetujuan install; program yang dijalankan tidak mewarisi izin internet unduhan. Jika batas tidak terbukti, jangan aktifkan eksekusi paket.
- Terbitkan APK bertanda tangan di GitHub Releases dan ulangi alur Python dan Go pada APK tersebut. Catat versi, digest, perangkat, dan hasil.

## Boundaries

- Mulai dari repositori Alpine arm64 yang didukung. Batasnya kompatibilitas paket dan sumbernya, bukan daftar paket pilihan Lumy. Ini bukan installer APK Android, driver sistem, shell bebas, atau runner skrip instalasi dari URL sembarang.
- Epic 2 tetap punya operasi bawaan; Epic 8 tetap memiliki identitas dan siklus hidup proyek. Epic 9 memiliki paket Linux yang dipasang sesuai kebutuhan dan jalur pemakaiannya. Epic 6 tetap memiliki instalasi dan eksekusi skill; fitur ini tidak membutuhkan skill.
- Gunakan bukti spike 6.2 untuk memilih boundary. Bukti mode CLI skill yang tidak me-mount workspace tidak menggantikan uji akses tulis ke workspace aktif dan penyimpanan persisten per proyek di Epic 9.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, R14, R8, C7, C8
- breakdown — `_bmad-output/initiative-lumynoid/tickets/tickets.toml`, Epic 9
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-7, AD-14, AD-15, AD-20, AD-27; kontrak pemasangan paket proyek ditetapkan saat refinement
- runtime — `_bmad-output/initiative-lumynoid/tickets/epic-skill-pihak-ketiga/tickets/tickets.toml`, spike 6.2
- release — `docs/release.md#6-cut-a-release`

## Notes

- Decision: 2026-11-27 — Pengguna menempatkan instalasi paket Linux umum di Epic 9. Python dan Go adalah uji penerimaan, bukan daftar paket yang diizinkan. Epic 9 tidak menjadi prasyarat rilis publik Epic 7.
