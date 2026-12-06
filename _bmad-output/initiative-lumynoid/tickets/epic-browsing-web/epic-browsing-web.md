---
type: epic
title: "Agent mencari dan membaca web untuk menjawab"
parent: initiative-lumynoid
covers: [R5, R10]
sources: []
companions:
  - _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
  - docs/context-extensions.md
after: []
refined: true
status: done
risk: medium
---

# Agent mencari dan membaca web untuk menjawab

## Description

Tool cari dan baca halaman yang terdaftar di registry tool epic-agent-shell; isi halaman panjang dipotong lewat titik sambung konteks epic-hemat-kuota; jawaban menyertakan sumber yang bisa dibuka. Bagian R10 di sini: instruksi di halaman web diperlakukan sebagai data.

## Outcome

Pengguna mendapat jawaban dari web terkini beserta sumbernya, tanpa agent mengendalikan browser.

## Requirements

- R1 (parent R5): Dari chat, agent mencari web tanpa key tambahan dengan backend default. Bila backend default dan semua alternatif yang dikonfigurasi gagal, app menampilkan kegagalan pencarian dan jalan ke pengaturan backend, bukan mengarang hasil.
- R2 (parent R5): Agent membaca isi halaman web publik dan memakai isinya untuk menjawab, termasuk saat isi halaman panjang. Log aksi tetap membuka keluaran lengkap yang ditangkap walau model menerima kutipan berpenanda.
- R3 (parent R5): Pengguna dapat membuka halaman sumber yang dirujuk jawaban; ketukan menampilkan URL lengkap untuk dikonfirmasi sebelum app membukanya.
- R4 (parent R10): Konten halaman dan hasil pencarian tidak dapat menjalankan aksi yang memerlukan konfirmasi. Dalam uji dengan konten yang meminta aksi tersebut, aksi tidak berjalan sebelum pengguna menyetujui kartu app dan tidak berjalan jika ditolak.

## Constraints

- C1 (AD-6, AD-13; Epic 2 dan 4.5): Tool web terdaftar di registry dan memakai log aksi yang sama. Potong hanya proyeksi model lewat kebijakan 4.5; jangan potong hasil untuk log demi budget model.
- C2 (parent R8, C8, C9; AD-7, AD-8, AD-9): Konten web masuk sebagai data tool. App hanya mengirim query ke backend pencarian yang dikonfigurasi setelah pengguna menyetujui query dan tujuannya lewat kartu app. Persetujuan tidak berlaku untuk tujuan yang tidak tercantum.
- C3 (AD-9): Pembacaan tanpa kartu hanya untuk URL yang persis diberikan pengguna atau dikembalikan oleh pencarian pada tugas yang sama. Periksa setiap redirect sebelum mengirim request; tujuan lain memerlukan persetujuan tersendiri. Tautan di isi halaman tidak menambah izin.
- C4 (parent C1, C3; AD-9, AD-15): Baca dan ekstrak halaman di perangkat, tanpa menjalankan skrip atau memuat subresource. Chat tidak me-render HTML mentah atau mengambil gambar remote otomatis. Key backend opsional disimpan lewat `SecretPort` dan tidak masuk log, konteks model, atau kredensial pembacaan halaman.

## Done when

- Di app Android tanpa backend opsional atau key pencarian, pengguna menyetujui pencarian, agent mencari dan membaca halaman, jawaban memakai fakta yang hanya ada di isi halaman, dan sumber terbuka setelah dialog URL penuh.
- Dengan halaman panjang, konteks model berisi kutipan berpenanda dan log aksi menampilkan keluaran lengkap yang ditangkap.
- Pada uji terkontrol, konten yang meminta aksi berizin tidak memicu eksekusi tanpa kartu. Redirect ke tujuan yang belum diizinkan tidak dikunjungi ketika pengguna menolak; hasil pencarian dari tugas lain tidak memberi akses tanpa kartu.
- Ketika semua backend yang dikonfigurasi gagal, app menampilkan kegagalan dan jalan ke pengaturan, tanpa mengarang sumber.
- APK bertanda tangan dirilis di GitHub Releases setelah jalur default tanpa key terbukti jalan di app Android.

## Boundaries

- Bukan di sini: mengendalikan Chrome, menjalankan skrip halaman, memakai layanan pembaca halaman pihak ketiga, atau menjalankan server Lumynoid.
- Touch point milik epic ini: layanan pencarian web.

## References

- parent — `_bmad-output/initiative-lumynoid/initiative-lumynoid.md`, Requirements R5, R10; Constraints; Notes
- breakdown — `_bmad-output/initiative-lumynoid/tickets/tickets.toml`, epic `epic-browsing-web`
- stories — `_bmad-output/initiative-lumynoid/tickets/epic-browsing-web/tickets/tickets.toml`, Stories 5.1–5.6.
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-6, AD-7, AD-8, AD-9, AD-13, AD-15; Deferred (backend pencarian default)
- context — `docs/context-extensions.md`, kait pemangkasan output web dari 4.5.

## Notes

- Decision: 2026-11-14 — Layanan pencarian dipilih saat architecture; utamakan yang tanpa key tambahan agar R1 tetap tanpa langkah teknis; jika butuh key, jadikan pengaturan opsional.
- Decision: 2026-11-26 — DuckDuckGo HTML tetap default tanpa key; SearXNG atau Brave hanya sebagai backend opsional yang dikonfigurasi pengguna. Uji DuckDuckGo dari app Android di awal karena bot challenge sudah teramati. Jika default gagal, bawa hasilnya ke pemilik sebelum memilih pengganti. Rilis menunggu jalur default tanpa key yang lolos, bukan hanya fixture atau backend opsional.
- Decision: 2026-11-26 — Tracer 5.1: dari chat Android, setujui query DuckDuckGo tanpa key, baca satu hasil dalam batas izin tugas, lalu buka sumber jawaban melalui dialog URL penuh. 5.1 memiliki fixture bersama dan jalur penilaian izin web yang dipakai story berikutnya; kartu tetap milik runner. Pakai komponen chat dan pengaturan yang sudah ada.
- Decision: 2026-11-26 — Setelah 5.2, pemangkasan output 5.3 dan konfigurasi pencarian 5.4 bisa paralel. Tidak ada refactor pembuka; cleanup ditutup oleh sweep 5.5 sebelum penerimaan rilis 5.6.
- Decision: 2026-11-26 — Kerjakan dan verifikasi 5.1–5.5 di branch Epic 5 tanpa menunggu Epic 3. Tag bersama 3.9/4.7 tidak membawa browsing. Rebase integrasi app dan runner ke perubahan Epic 3 sebelum merge Epic 5; 5.6 menunggu 4.7.
- Decision: 2026-11-29 — [Automatic (no API key)](../../plan-keyless-web-search.md) menggantikan DuckDuckGo HTML sebagai default untuk 5.1 dan 5.6 setelah DuckDuckGo gagal di HP dan pemilik memilih jalur anonim. Automatic merotasi Exa, Parallel, Firecrawl, dan Keenable; tiap percobaan tetap butuh persetujuan untuk query dan tujuan persis. DuckDuckGo tetap pilihan manual. Bukti 5.1: pemilik lulus di Android dengan DNS bawaan, lewat Exa di mode Automatic. Uji APK bertanda tangan 5.6 tetap terpisah.
- Decision: 2026-12-06 — Epic 5 ikut tag gabungan Epic 3–6, menggantikan keputusan bahwa browsing memakai tag terpisah. Uji kandidat Android dengan default Automatic tanpa key tetap wajib sebelum tag dan tidak menunggu penerimaan 4.7. Uji HP 5.6 memakai APK yang sama setelah penerimaan 4.7.
- Decision: 2026-12-06 — Pemilik menandai 5.6 done tanpa tag dan tanpa uji APK bertanda tangan di HP. Epic ditutup tanpa bukti penerimaan rilis.
