---
type: epic
title: "Agent menjalankan shell bebas dan proses latar"
parent: initiative-lumynoid
covers: [R4, R8, R16]
sources:
  - _bmad-output/initiative-lumynoid/initiative-lumynoid.md
companions:
  - _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
after: []
refined: true
status: done
risk: high
---

# Agent menjalankan shell bebas dan proses latar

## Description

Dari chat proyek dan chat biasa, agent menjalankan perintah bash apa pun (pipe, `&&`, redirect, skrip) di lingkungan paket bersama lewat PRoot, dengan `/workspace` dan `/skills`. Setiap perintah tampil di kartu; pengguna bisa mengizinkan semua perintah di chat itu. Proses apa pun, seperti dev server, `npm start` atau watcher, bisa berjalan di latar setelah giliran agent selesai: agent membaca log-nya dan menghentikannya, pengguna melihat dan menghentikannya, dan app membuka server lokal di pratinjau. Tool bash menggantikan `shell_package_run` untuk model (keputusan 2026-12-10).

## Outcome

Pengguna menyuruh agent mengerjakan proyek seperti di laptop, termasuk menjalankan dan melihat dev server, tanpa terminal dan tanpa batas satu program per panggilan.

## Requirements

- R1 (parent R4): Agent menyelesaikan tugas coding dengan tool terstruktur untuk membaca dan menulis file proyek serta perintah shell bebas yang menjalankan program dari paket yang dipasang pengguna (R14); app tidak membawa paket npm atau skrip bawaan. Pengguna melihat aksi dan hasil di kartu aktivitas. Runtime Linux aktif hanya saat dibutuhkan atau selama proses latar yang dimulai agent berjalan (R16).
- R2 (parent R8): Aksi merusak, aksi keuangan, dan pengiriman data keluar tidak berjalan tanpa persetujuan yang sesuai dari kartu app. Untuk perintah shell, termasuk skrip dan CLI skill, persetujuan itu adalah kartu eksekusi per perintah yang menampilkan perintah lengkapnya, tanpa preview transaksi khusus; pengguna bisa mengizinkan semua perintah di satu chat, dan izin itu berakhir saat chat ditutup atau dihapus. Akses di luar izin tidak boleh berjalan diam-diam. Teks LLM tidak bisa membuat kartu persetujuan atau aktivitas.
- R3 (parent R16): Dari chat proyek maupun chat biasa, agent memulai perintah apa pun sebagai proses latar (server, watcher, proses lama) yang tetap berjalan setelah giliran agent selesai, membaca log-nya, dan menghentikannya; pengguna melihat proses yang berjalan dan bisa menghentikannya, dan membuka server lokal (localhost:<port>) di pratinjau app. Proses berhenti saat dihentikan, atau saat chat atau proyeknya dihapus. Tugas terjadwal tidak menjalankan perintah shell atau proses latar.

## Done when

- Dari chat proyek dan chat biasa, agent menjalankan perintah bash dengan pipe dan `&&` setelah kartu yang menampilkan perintah lengkapnya disetujui. Decline tidak menjalankan apa pun, dan output serta kode keluarnya terlihat.
- Setelah "izinkan semua perintah di chat ini", perintah berikutnya di chat itu jalan tanpa kartu tetapi tetap tercatat di log; chat lain masih meminta kartu, dan izin hilang setelah app dihentikan atau chat dihapus.
- Agent menjalankan `npm run dev` di latar: server tetap hidup setelah giliran agent selesai, agent membaca log-nya di giliran berikutnya, dan pratinjau app membuka `localhost:<port>`.
- Pengguna melihat proses yang berjalan dan menghentikannya; menghapus chat atau proyeknya juga menghentikan proses itu beserta proses anaknya.
- Tugas terjadwal tidak mendapat `shell_exec` atau `shell_process_*`. Chat lama dengan kartu `shell_package_run` tetap terbuka.
- APK debug dari CI diuji di HP arm64 tanpa root.

## Boundaries

- Bukan di sini: layar terminal interaktif untuk pengguna (C2), shell untuk tugas terjadwal, dan isolasi keamanan. PRoot satu UID tetap tanpa isolasi (C8).
- Epic 9 tetap memiliki pemasangan dan penghapusan paket (`shell_package_plan`, `shell_package_install`, `shell_package_remove`); epic ini hanya mengganti jalur eksekusi.
- Epic 6 tetap memiliki pemasangan skill; skrip skill berjalan lewat tool bash epic ini.
- Epic 2 tetap memiliki pratinjau file dan HTML; epic ini menambah pratinjau server lokal.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, Requirements R4, R8, R16; Constraints C2, C5, C6, C8
- breakdown — `_bmad-output/initiative-lumynoid/tickets/tickets.toml`, Epic 11
- stories — `_bmad-output/initiative-lumynoid/tickets/epic-shell-bebas/tickets/tickets.toml`
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-29 (shell bebas dan proses latar), dengan AD-7, AD-14, AD-18, AD-20, AD-22, AD-27, AD-28 yang diubah 2026-12-10

## Notes

- Decision: 2026-12-10 — Pemilik membuat epic baru untuk shell bebas dan proses latar, bukan membuka lagi Epic 9; pratinjau `localhost:<port>` masuk cakupan sebagai story sendiri; tool bash menggantikan `shell_package_run` untuk model.
- Decision: 2026-12-10 — Architecture AD-29 menjawab dua pertanyaan terbuka: paling banyak 5 proses latar, tanpa batas waktu, FGS `specialUse` dengan wake lock selama proses berjalan (pilihan pemilik), proses mati bersama app tanpa restart otomatis.
- Decision: 2026-12-10 — Epic diperhalus dari baris parent R4, R8, R16 dan AD-29 saja.
- Decision: 2026-12-10 — Tracer bullet adalah story 1 (`shell_exec` dengan kartu per perintah). Story proses latar dipecah: sisi agent (2) lalu sisi pengguna dan penghapusan (3); izin per chat (4) menunggu 3 karena memakai cleanup hapus chat. Proses latar di urutan kedua karena paling tidak pasti (batas proses, memori Android 17, PRoot saat lingkungan ditukar).
- Decision: 2026-12-10 — Cek HP dikumpulkan di akhir epic pada satu APK CI, seperti Epic 6 (pilihan pemilik); tiap story mencatat ceknya.
- Decision: 2026-12-10 — "Chat ditutup" di R2 berarti proses app berhenti (Assumption initiative 2026-12-10, AD-29); meninggalkan layar chat tidak mencabut izin.
- Decision: 2026-12-10 — Cek HP epic ini memakai APK debug CI, menyimpang dari AD-25 (uji HP memakai APK rilis); Epic 7 menguji ulang di kandidat bertanda tangan, seperti Epic 6.
- Decision: 2026-12-10 — Story tidak menunggu entri Epic 10 yang masih `review`: 10.1–10.5 sudah lulus cek HP dan kodenya ada di `main`, jadi menunggu statusnya hanya memblok tanpa manfaat.
- Decision: 2026-12-10 — Tanpa run `bmad-ux` (pilihan pemilik): daftar proses latar, penanda izin per chat dengan tombol cabut, dan pratinjau server memakai komponen Monochrome + Pink yang sudah ada; ini bukan fitur tanpa desain yang dihapus menurut aturan Epic 10.
- Decision: 2026-12-11 — Epic 11 ditutup. 11.1–11.6 dibangun dan dipush (285745a, 44869aa, db7ee64, bbb530d, 8e3cd5a, be0c9d5), CI hijau (run 48708412245). Pemilik menguji APK debug CI itu di HP dan menyatakan cek 11.1–11.6 lulus. Temuan yang ditunda tetap tercatat di `deferred-work.md`. Uji ulang di kandidat APK v1 bertanda tangan tetap di Epic 7.
- Waits on epic-paket-linux because: lingkungan paket bersama dan eksekusi PRoot berkartu.
- Waits on epic-skill-pihak-ketiga because: workspace sementara chat biasa dan bind `/skills`.
- Waits on epic-agent-shell because: AgentService (FGS), pratinjau artefak, dan kartu konfirmasi.
