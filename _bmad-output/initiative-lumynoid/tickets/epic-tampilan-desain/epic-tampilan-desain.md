---
type: epic
title: "App tampil sesuai desain Lumynoid"
parent: initiative-lumynoid
covers: [R15]
sources:
  - _bmad-output/initiative-lumynoid/initiative-lumynoid.md
companions:
  - _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
after: []
refined: true
risk: medium
---

# App tampil sesuai desain Lumynoid

## Description

App yang sekarang memakai Material 3 bawaan dengan warna wallpaper, tombol teks, dan ikon Android default. Epic ini menerapkan desain Wonder "Lumynoid — Monochrome + Pink" ke layar yang sudah ada, sebelum penguji awam Rilis Publik melihatnya.

## Outcome

Pengguna mengenali Lumynoid dari ikon dan tampilannya, dan menemukan pengaturan serta skill di layar tersendiri.

## Requirements

- R1 (parent R15): Layar v1 dan ikon app memakai tampilan desain "Lumynoid — Monochrome + Pink" dalam mode terang dan gelap, tanpa mengikuti warna wallpaper dan tanpa fitur baru; aksi yang kini ada di menu chat boleh dikumpulkan di layar Settings dan Skills.

## Done when

- Di HP pemilik, ikon app dan artboard yang disebut di `verify` tiap story cocok dalam mode terang dan gelap: warna, font Geist, ikon, tata letak. Mengganti wallpaper tidak mengubah warna app.
- Semua aksi yang ada sebelum epic ini masih bisa dicapai dari layar.
- Tes yang sudah ada tetap lulus, dan APK rilis lolos cek dependensi AD-17.
- Hasilnya sudah di `main` dan lolos cek HP pemilik pada APK debug. Pengiriman bertanda tangan lewat kandidat v1 Epic 7 (Decision 2026-12-07).

## Boundaries

- Perilaku dan teks app yang berlaku menang atas contoh di artboard.
- Tidak dibuat: layar Binance wallet, tiruan notifikasi layar kunci (digambar Android), variasi maskot, hitungan file dan paket di daftar Projects, baris Appearance dan Crash reports di Settings, judul langkah agent atau data lain yang belum dimiliki app.
- Layar tanpa artboard (Web Search, dialog skill) hanya mengikuti tema dan komponen bersama.
- Must not change: kartu hanya dibuat dari event bertipe dengan judul dari tool (AD-10, C9); kartu persetujuan tetap menampilkan panggilan lengkap tanpa dipotong.
- Must not change: dialog link menampilkan URL lengkap yang bisa digulir (AD-9).
- Must not change: dari pemasangan sampai jawaban pertama hanya lewat layar app, termasuk "Save anyway" saat tes koneksi gagal (R1, story 1.9).
- Teks baru berbahasa Inggris di `strings.xml`; tombol ikon punya `contentDescription` dari sana.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, R15, R1, R8, C9
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-9, AD-10, AD-17, Consistency Conventions
- design — Wonder, file "Lumynoid — Monochrome + Pink": https://app.wonder.so/lusalhi/files/01a20d3b-d06a-7b60-b78a-459b3e1a4412
- logo — `design/logo/api-bot/`
- stories — `_bmad-output/initiative-lumynoid/tickets/epic-tampilan-desain/tickets/tickets.toml`

## Notes

- Decision: 2026-12-07 — Pemilik menyetujui versi ringkas lima story. Story 1 adalah tracer bullet. Urutannya satu jalur 1→5 karena story berbagi `ProviderScreens.kt`, menu chat, dan routing layar.
- Decision: 2026-12-07 — Setelah 10.3, pemilik melihat hasilnya di HP lalu memutuskan 10.4 dan 10.5 tetap di v1 atau pindah ke v1.x.
- Decision: 2026-12-07 — Tanpa story rilis sendiri; cek HP memakai APK debug (terpasang berdampingan dengan app rilis), dan rilis bertanda tangan mengikuti kandidat v1.
- Decision: 2026-12-07 — Cek HP digabung: 10.1–10.3 pada satu APK debug di checkpoint 10.3; 10.4–10.5 pada APK kedua sebelum 10.6.
- Decision: 2026-12-09 — Pemilik melewati cek APK skillCheck di 10.6 karena 6.12 menghapus buildType itu. 10.6 ditutup setelah cek HP biasa.
