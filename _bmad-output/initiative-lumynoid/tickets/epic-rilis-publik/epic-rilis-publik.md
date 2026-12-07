---
type: epic
title: "Lumynoid v1 terbit untuk umum"
parent: initiative-lumynoid
covers: [R1]
sources: []
companions:
  - _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
after: []
refined: false
risk: medium
---

# Lumynoid v1 terbit untuk umum

## Description

Penutup v1: sesi penguji awam di seluruh app, dan rilis v1 sebagai APK di GitHub Releases. Bagian R1 di sini: penguji awam memastikan seluruh app, bukan hanya chat pertama, bisa dipakai tanpa terminal dan tanpa dokumentasi.

## Outcome

Orang awam bisa menemukan, memasang, dan memakai Lumynoid v1 dari GitHub Releases.

## Done when

- Penguji awam yang belum pernah melihat Lumynoid menyelesaikan satu chat biasa, satu tugas coding di proyek, satu jawaban dari web, dan satu tugas terjadwal tanpa terminal dan tanpa dokumentasi.
- Uji rilis mengulang upgrade yang mempertahankan data Epic 2 dan alur dua chat di proyek yang sama: file dapat digunakan ulang tanpa membawa riwayat chat lain atau memberi akses ke proyek lain.
- Sebelum tag v1, penguji mengulangi pemasangan dan matriks eksekusi CLI Linux glibc dari 9.7 pada satu kandidat APK bertanda tangan di HP arm64 tanpa root. Matriks harus lulus dari chat tanpa VPS, terminal manual, atau APK pendamping.
- Rilis v1 tersedia sebagai APK bertanda tangan di GitHub Releases.

## Boundaries

- Bukan di sini: fitur baru; temuan sesi penguji yang butuh fitur menjadi tiket di epic pemiliknya.
- Bukan di v1: Google Play dan F-Droid (C14); verifikasi developer sudah di epic-chat-dan-provider.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, Requirements R1; Constraints; Notes
- CLI Linux — [Epic 9](../epic-paket-linux/epic-paket-linux.md), penanggung jawab R14; bukti 9.7 untuk glibc wajib sebelum rilis publik.
- breakdown — `_bmad-output/initiative-lumynoid/tickets/tickets.toml`, epic `epic-rilis-publik`
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-17, AD-24, AD-25; Deferred (PSE Komdigi, retensi riwayat)

## Notes

- Decision: 2026-11-14 — Aturan inklusi F-Droid (tanpa library non-free) dicek saat architecture memilih dependensi, bukan di epic ini.
- Decision: 2026-11-14 — Pengajuan F-Droid dan keputusan Play keluar dari epic ini: v1 hanya di GitHub Releases (C14); verifikasi developer pindah ke epic-chat-dan-provider.
- Decision: 2026-11-22 — Rilis Publik menunggu Epic 8 untuk uji integrasi Projects; implementasi dan uji penerimaan fitur tetap milik Epic 8.
- Decision: 2026-12-04 — Rilis Publik juga menunggu kandidat bertanda tangan 9.7 dan mengulang matriks CLI musl serta glibc pada kandidat v1. Implementasi dan bukti pertama tetap milik Epic 9.
- Decision: 2026-12-06 — K19: matriks CLI Linux pada kandidat v1 hanya glibc; musl tidak lagi menjadi syarat. Menggantikan sisi musl pada keputusan 2026-12-04.
- Decision: 2026-12-07 — Rilis Publik menunggu Epic 10 (R15): penguji awam melihat tampilan sesuai desain. Kandidat v1 juga menjadi rilis bertanda tangan pertama Epic 10.
