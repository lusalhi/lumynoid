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
refined: false
risk: high
---

# Agent menjalankan shell bebas dan proses latar

## Description

Dari chat proyek dan chat biasa, agent menjalankan perintah bash apa pun (pipe, `&&`, redirect, skrip) di lingkungan paket bersama lewat PRoot, dengan `/workspace` dan `/skills`. Setiap perintah tampil di kartu; pengguna bisa mengizinkan semua perintah di chat itu. Proses apa pun, seperti dev server, `npm start` atau watcher, bisa berjalan di latar setelah giliran agent selesai: agent membaca log-nya dan menghentikannya, pengguna melihat dan menghentikannya, dan app membuka server lokal di pratinjau. Tool bash menggantikan `shell_package_run` untuk model (keputusan 2026-12-10).

## Outcome

Pengguna menyuruh agent mengerjakan proyek seperti di laptop, termasuk menjalankan dan melihat dev server, tanpa terminal dan tanpa batas satu program per panggilan.

## Done when

- Dari chat proyek dan chat biasa, agent menjalankan perintah bash dengan pipe dan `&&` setelah kartu yang menampilkan perintah lengkapnya disetujui. Decline tidak menjalankan apa pun, dan output serta kode keluarnya terlihat.
- Setelah "izinkan semua perintah di chat ini", perintah berikutnya di chat itu jalan tanpa kartu tetapi tetap tercatat di log; chat lain masih meminta kartu, dan izin hilang setelah app dihentikan atau chat dihapus.
- Agent menjalankan `npm run dev` di latar: server tetap hidup setelah giliran agent selesai, agent membaca log-nya di giliran berikutnya, dan pratinjau app membuka `localhost:<port>`.
- Pengguna melihat proses yang berjalan dan menghentikannya; menghapus chat atau proyeknya juga menghentikan proses itu beserta proses anaknya.
- Tugas terjadwal tidak mendapat tool shell. Chat lama dengan kartu `shell_package_run` tetap terbuka.
- APK debug dari CI diuji di HP arm64 tanpa root.

## Boundaries

- Bukan di sini: layar terminal interaktif untuk pengguna (C2), shell untuk tugas terjadwal, dan isolasi keamanan. PRoot satu UID tetap tanpa isolasi (C8).
- Epic 9 tetap memiliki pemasangan dan penghapusan paket (`shell_package_plan`, `shell_package_install`, `shell_package_remove`); epic ini hanya mengganti jalur eksekusi.
- Epic 6 tetap memiliki pemasangan skill; skrip skill berjalan lewat tool bash epic ini.
- Epic 2 tetap memiliki pratinjau file dan HTML; epic ini menambah pratinjau server lokal.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, Requirements R4, R8, R16; Constraints C2, C5, C6, C8
- breakdown — `_bmad-output/initiative-lumynoid/tickets/tickets.toml`, Epic 11
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-20, AD-22, AD-28 (usang untuk R16 sampai diperbarui)

## Notes

- Decision: 2026-12-10 — Pemilik membuat epic baru untuk shell bebas dan proses latar, bukan membuka lagi Epic 9; pratinjau `localhost:<port>` masuk cakupan sebagai story sendiri; tool bash menggantikan `shell_package_run` untuk model.
- Open question: Berapa lama proses latar boleh hidup dan berapa yang boleh jalan bersamaan, dan tipe FGS apa yang dipakai (`dataSync` dibatasi 6 jam per 24 jam); diputuskan di architecture.
- Open question: Apa yang terjadi pada proses latar saat Android mematikan app; diputuskan di architecture.
- Waits on epic-paket-linux because: lingkungan paket bersama dan eksekusi PRoot berkartu.
- Waits on epic-skill-pihak-ketiga because: workspace sementara chat biasa dan bind `/skills`.
- Waits on epic-agent-shell because: AgentService (FGS), pratinjau artefak, dan kartu konfirmasi.
