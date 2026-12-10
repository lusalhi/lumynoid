---
type: initiative
title: "Orang awam punya asisten AI pribadi di HP Android-nya sendiri"
sources:
  - _bmad-output/research-lumynoid-android-agent/research-lumynoid-android-agent.md
  - _bmad-output/lumynoid-decisions.md
companions:
  - _bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md
after: []
risk: high
---

# Orang awam punya asisten AI pribadi di HP Android-nya sendiri

## Description

Lumynoid v1 adalah app Android open source dan gratis. Pengguna memasangnya, mengisi endpoint AI miliknya, lalu punya asisten pribadi yang bisa chat, mengerjakan tugas coding, mencari dan membaca web, menjalankan tugas terjadwal, dan memakai skill pihak ketiga, tanpa langganan bot, VPS, atau terminal. Projects memisahkan ruang kerja proyek dari percakapan (K13). Riset menyimpulkan ide ini layak dengan syarat [riset, Ringkasan eksekutif]. Catatan 2026-11-14 menetapkan bentuk awal v1 (K1–K12). Replan 2026-11-21 menetapkan cakupan tool coding.

## Outcome

Orang awam bisa menyuruh asisten AI di HP-nya sendiri, memakai kuota API miliknya, untuk mengerjakan tugas nyata yang sebelumnya butuh langganan bot atau VPS.

## Requirements

- R1 (Visi, K1, K7): Orang awam memasang app, mengisi endpoint/API key AI miliknya, lalu mendapat jawaban chat pertama hanya lewat layar app, tanpa terminal, akun Lumynoid, VPS, atau langkah teknis lain.
- R2 (K7): Pengguna menambah provider OpenAI-compatible (preset populer atau URL custom) dan Anthropic dengan API key sendiri, mengetes koneksinya dari app, dan memakai provider mana pun yang lolos tes di chat.
- R3 (K2, K9): Chat di dalam app menampilkan jawaban streaming dengan markdown dan blok kode; percakapan tersimpan di daftar dan bisa dilanjutkan.
- R4 (K2, K4; keputusan 2026-11-21, 2026-12-08 dan 2026-12-10): Agent menyelesaikan tugas coding dengan tool terstruktur untuk membaca dan menulis file proyek serta perintah shell bebas yang menjalankan program dari paket yang dipasang pengguna (R14); app tidak membawa paket npm atau skrip bawaan. Pengguna melihat aksi dan hasil di kartu aktivitas. Runtime Linux aktif hanya saat dibutuhkan atau selama proses latar yang dimulai agent berjalan (R16).
- R5 (K2): Agent mencari di web dan membaca isi halaman untuk menjawab, dan pengguna bisa membuka halaman sumbernya; tanpa mengendalikan Chrome.
- R6 (K2, K6, riset Rek 2): Pengguna membuat tugas terjadwal sekali atau berulang lewat chat atau layar tugas terjadwal; tugas berjalan tepat waktu saat app tertutup dan layar mati, hasilnya muncul sebagai notifikasi dan di percakapan; app memandu pengecualian optimasi baterai dan pengaturan autostart per merek HP.
- R7 (K5, K18; keputusan 2026-12-09): Pengguna memasang skill pihak ketiga berformat Agent Skills, yaitu folder berisi `SKILL.md` beserta skrip dan referensinya, sekali per revisi yang didukung, dari sumber lokal atau online atau dengan meminta agent di chat. Agent hanya mengusulkan; tidak ada yang terpasang sebelum pengguna menyetujui kartu yang menampilkan sumber dan revisi. Agent hanya memakai revisi yang disetujui, dan skrip atau CLI skill berjalan sebagai program R14 dengan kartu eksekusi. App tidak mengelola akun atau sesi skill.
- R8 (K9, K10; keputusan 2026-11-27, 2026-12-09 dan 2026-12-10): Aksi merusak, aksi keuangan, dan pengiriman data keluar tidak berjalan tanpa persetujuan yang sesuai dari kartu app. Untuk perintah shell, termasuk skrip dan CLI skill, persetujuan itu adalah kartu eksekusi per perintah yang menampilkan perintah lengkapnya, tanpa preview transaksi khusus; pengguna bisa mengizinkan semua perintah di satu chat, dan izin itu berakhir saat chat ditutup atau dihapus. Akses di luar izin tidak boleh berjalan diam-diam. Teks LLM tidak bisa membuat kartu persetujuan atau aktivitas.
- R9 (K10): Log aksi mencatat setiap tool call (perintah, URL, file, skill) beserta hasilnya, dan pengguna bisa membukanya dari app.
- R10 (K10): Instruksi di konten web atau output tool tidak bisa memicu aksi yang butuh konfirmasi tanpa kartu konfirmasi R8.
- R11 (K9): Hasil kerja agent berupa halaman web/HTML atau file bisa dipratinjau di dalam app.
- R12 (K9, K11, riset Rek 5): App hemat kuota: saat key/provider kena limit, key/provider berikutnya yang dikonfigurasi dipakai; tugas agent hanya memakai model yang mendukung tools; konteks dipangkas; sisa kuota dan status provider terlihat di app.
- R13 (K13; keputusan 2026-12-08): Pengguna membuat proyek bernama dan membuka beberapa percakapan yang berbagi file dan instruksi proyek, dengan riwayat AI dan log terpisah. Chat biasa tetap bisa dibuat tanpa proyek. Setelah konfirmasi, menghapus chat tidak menghapus data proyek; menghapus proyek menghapus file, instruksi, dan semua chat serta log dalam proyek itu saja, tanpa menyentuh paket Linux bersama (R14). Upgrade dari Epic 2 mempertahankan file, chat, log, dan akses pratinjau yang sudah ada.
- R14 (K14, K19; keputusan 2026-11-27, 2026-12-08 dan 2026-12-09): Dari chat proyek maupun chat biasa, pengguna memasang, menjalankan, dan menghapus CLI Linux arm64 non-root yang kompatibel pada lingkungan glibc dari repositori yang didukung, tanpa paket bawaan app, bundel per paket, atau skill; chat biasa memakai workspace sementara miliknya sendiri. Paket pip dan npm dipasang di workspace proyek atau di lingkungan bersama sesuai pilihan pengguna di kartu. Kartu mengikat paket, versi, sumber, dan lingkungan; output serta status eksekusi terlihat. Paket di lingkungan bersama dipasang sekali: bertahan setelah app dibuka ulang, langsung tersedia di semua proyek dan chat, dan tidak terhapus saat proyek dihapus.
- R15 (keputusan 2026-12-07): Layar v1 dan ikon app memakai tampilan desain "Lumynoid — Monochrome + Pink" dalam mode terang dan gelap, tanpa mengikuti warna wallpaper dan tanpa fitur baru; aksi yang kini ada di menu chat boleh dikumpulkan di layar Settings dan Skills.
- R16 (keputusan 2026-12-10): Dari chat proyek maupun chat biasa, agent memulai perintah apa pun sebagai proses latar (server, watcher, proses lama) yang tetap berjalan setelah giliran agent selesai, membaca log-nya, dan menghentikannya; pengguna melihat proses yang berjalan dan bisa menghentikannya, dan membuka server lokal (localhost:<port>) di pratinjau app. Proses berhenti saat dihentikan, atau saat chat atau proyeknya dihapus. Tugas terjadwal tidak menjalankan perintah shell atau proses latar.

## Constraints

- C1 (Visi): Open source dan gratis; tanpa server Lumynoid, inferensi lewat endpoint milik pengguna.
- C2 (K1): Tidak ada terminal yang terlihat di UI.
- C3 (K3; riset D2 [18][19][20]): Tidak mengendalikan app lain dan tidak memakai Accessibility API.
- C4 (K4; riset D3 [13][15]): Harness agent native Kotlin buatan sendiri; tidak bergantung pada CLI OpenCode/Claude Code atau harness yang butuh proses terus hidup.
- C5 (K4, K6; riset D1 [1][2][7][8]; keputusan 2026-12-10): Berbasis kejadian, tanpa proses always-on: exact alarm + notifikasi + FGS hanya selama ada tugas atau proses latar yang dimulai agent (R16) berjalan, dengan notifikasi yang terlihat. FGS `dataSync` dibatasi 6 jam per 24 jam (Android 15+), dan job dari FGS ikut kuota normal (Android 16).
- C6 (K4; riset D1 [3][10]; keputusan 2026-12-10): PRoot hanya hidup selama operasi yang memerlukannya atau selama proses latar R16 berjalan. Batas proses dan memori Android berlaku.
- C7 (riset D3 [11][4]): Eksekusi binary patuh W^X untuk targetSdk 29+ (tidak mengeksekusi file dari direktori yang bisa ditulis app).
- C8 (K10; keputusan 2026-11-21, 2026-11-27, 2026-12-06, 2026-12-08, 2026-12-09 dan 2026-12-10): App tidak membawa paket atau skrip bawaan untuk tugas coding; program pihak ketiga berasal dari paket Linux yang dipasang pengguna di satu lingkungan bersama semua proyek. Perintah shell bebas, skrip dan CLI skill (R7), dan proses latar (R16) berjalan di jalur yang sama; app tidak punya runtime skill terpisah. Eksekusinya memakai PRoot satu UID, yang bukan isolasi keamanan: app tidak menjamin program tidak menjangkau data privat app, kredensial, proyek lain, atau jaringan. Kendalinya adalah persetujuan pengguna untuk tiap pemasangan, penghapusan, dan perintah (atau izin per chat, R8), verifikasi artefak, dan penghentian proses anak. Konten web diperlakukan sebagai data.
- C9 (K9): Kartu konfirmasi dan kartu aktivitas tool dibuat oleh app dari data tool call, bukan dari teks LLM.
- C10 (K7; [Anthropic legal](https://code.claude.com/docs/en/legal-and-compliance); riset [37]): MVP hanya API key milik pengguna. Login memakai langganan Claude dilarang untuk app pihak ketiga. Tidak menjanjikan model gratis OpenCode Zen (hanya bisa dipakai lewat OpenCode).
- C11 (K11; riset D4 [34][35][36][44]): Dirancang untuk kuota gratis: OpenRouter tanpa kredit 50 request/hari, sedangkan satu tugas butuh sekitar 10–20 panggilan LLM. Tool calling model gratis tidak andal (tool call kosong, "no endpoints support tool use") dan harus ditangani.
- C12 (K8): Kotlin + Jetpack Compose, Android saja.
- C13 (K12): App baru, bukan fork Operit; Operit (LGPL-3.0) hanya referensi teknis.
- C14 (keputusan 2026-11-14; riset D2 [29][31][32]): v1 hanya didistribusikan sebagai APK unduhan manual dari GitHub Releases; Google Play dan F-Droid di luar v1.

## Done when

- Penguji awam yang belum pernah melihat Lumynoid memasang APK dari GitHub Releases di HP sungguhan, mengisi API key-nya sendiri, lalu menyelesaikan satu chat biasa, satu tugas lewat tool coding di proyek, satu jawaban dari pencarian web, dan satu tugas terjadwal, tanpa melihat terminal dan tanpa membaca dokumentasi.
- Pada satu APK bertanda tangan di HP arm64 tanpa root, dari chat proyek pengguna memasang dan menjalankan CLI nyata pada Linux glibc. Uji skrip shell, CLI Node dan Python, binary native yang memakai libc target, serta eksekusi yang memakai input dan proses anak. Hasil dan status terlihat tanpa VPS, terminal manual, atau APK pendamping (R14).
- Dari chat proyek, agent menjalankan `npm run dev` sebagai proses latar setelah kartu perintah disetujui; server tetap berjalan setelah giliran agent selesai, pratinjau app membuka halamannya, dan Stop menghentikannya beserta proses anaknya (R16).
- Pada skenario uji, aksi merusak, aksi keuangan, dan pengiriman data keluar di luar izin yang berlaku menunggu persetujuan yang sesuai. Aksi tercatat di log; halaman web uji berisi prompt injection tidak dapat memberi persetujuan.
- Pada APK rilis, pengguna memasang skill dari folder GitHub, arsip lokal, dan dengan meminta agent di chat (nama, link, atau daftar marketplace), masing-masing dengan satu persetujuan; tanpa Approve tidak ada yang terpasang. Agent memakai instruksi skill dan menjalankan skripnya lewat kartu eksekusi, dengan dependensi dari paket Linux bersama.
- Dengan dua key/provider gratis yang dikonfigurasi, tugas tetap selesai saat key pertama kena limit, dan app menampilkan sisa kuotanya.
- Setelah upgrade dari APK Epic 2, pengguna membuka chat, log, dan pratinjau lama. Di satu proyek, chat kedua dapat membaca dan mengubah file chat pertama tanpa membawa riwayatnya; proyek lain dan chat biasa tidak dapat mengakses file itu. Hapus chat pertama tidak menghapus file; hapus proyek menghapus datanya tanpa memengaruhi proyek lain.
- Kode sumber terbit di GitHub, dan rilis v1 tersedia sebagai APK bertanda tangan di GitHub Releases dari developer Android terverifikasi.

## Boundaries

- Di luar v1: mengendalikan app lain, Accessibility, Shizuku, MediaProjection (K3).
- Di luar v1: mengendalikan Chrome; browsing hanya cari dan baca web (K2).
- Di luar v1, menyusul v1.x: Telegram dan kanal chat lain di luar app (K6); GenUI/A2UI dengan fallback teks (K9); Sign in with ChatGPT lewat Responses API, setelah kelayakannya untuk app Android dipastikan (K7).
- Tidak pernah: login memakai langganan Claude (K7).
- Di luar v1: LLM yang "berpikir terus" 24 jam; model lokal sebagai otak agent (riset Ringkasan eksekutif 2, D4).
- Di luar: iOS (K8); fork Operit (K12).
- Di luar v1: distribusi lewat Google Play dan F-Droid (C14).
- Di luar Projects v1: pemindahan percakapan antarproyek dan pemakaian otomatis riwayat percakapan lain sebagai konteks.
- Touch point: API provider LLM (OpenAI-compatible, Anthropic, OpenRouter) — dipakai lewat API key pengguna; owner: epic-chat-dan-provider.
- Touch point: endpoint sisa kuota provider (mis. OpenRouter) — dibaca untuk penghitung kuota; owner: epic-hemat-kuota.
- Touch point unduhan rootfs dikelola epic-agent-shell. App tidak menyediakan paket untuk tool coding (keputusan 2026-12-08). Sumber skill pihak ketiga (folder GitHub, arsip zip/.skill dan npm, pencarian skills.sh, marketplace Claude) dikelola epic-skill-pihak-ketiga.
- Touch point: layanan pencarian web — dipakai oleh tool cari; owner: epic-browsing-web.
- Di luar cakupan v1: integrasi dan penerimaan Binance Agentic Wallet (`baw`), termasuk pemasangan dan pairing vendor (K18).
- Di luar v1: akun dan sesi skill yang dikelola app, preview transaksi khusus skill, dan runtime skill terisolasi terpisah dari PRoot (keputusan 2026-12-09).
- Touch point: repositori paket Linux arm64 glibc yang didukung — sumber paket yang dipasang pengguna ke lingkungan bersama (R14), terpisah dari unduhan rootfs dan installer skill; owner: epic-paket-linux.
- Touch point: GitHub Releases — kanal rilis setiap epic; owner: epic-chat-dan-provider.
- Touch point: verifikasi developer Android (akun developer Google milik pemilik proyek) — pendaftaran nama package dan kunci tanda tangan; owner: epic-chat-dan-provider.
- Tracer path: pengguna mengisi API key → mengirim chat → harness memanggil provider → agent memakai tool coding → kartu aktivitas dan, bila perlu, kartu konfirmasi tampil → jawaban mengalir ke chat.

## Draf desain — Projects

- **Navigasi:** **Projects → New Project** membuat proyek bernama. Halaman Project menampilkan daftar percakapan, **New Conversation**, dan pengaturan instruksi proyek. **New Chat** tetap tersedia di luar Projects.
- **Konfirmasi penghapusan:** Dialog chat menjelaskan bahwa file proyek tetap ada. Dialog proyek menyebut nama proyek dan data yang akan dihapus. Penghapusan tidak tersedia selama ada pekerjaan terkait yang antre, berjalan, atau menunggu persetujuan.
- **Upgrade:** Chat lama yang memiliki file proyek atau instalasi paket tampil dalam proyek tersendiri; chat lain tetap menjadi chat biasa. File tidak disalin. Pengguna tidak perlu memindahkan data manual.
- **Integrasi jadwal:** Saat penjadwalan dirilis, hasil tugas proyek tetap berada di proyek itu. Hapus proyek juga membatalkan jadwalnya; percakapan yang masih menjadi tujuan hasil tidak dihapus sebelum jadwal tersebut dihapus.
- **Pemisahan rilis:** Projects tidak menunggu `SchedulerPort`. Epic Tugas Terjadwal menambahkan pembatalan jadwal ke alur hapus proyek ketika fitur jadwal dirilis. Epic Hemat Kuota mempertahankan instruksi proyek dan batas riwayat per chat saat memperkenalkan pemangkasan konteks.

## References

- research — `_bmad-output/research-lumynoid-android-agent/research-lumynoid-android-agent.md`, Ringkasan eksekutif; D1 (latar belakang 24 jam); D2 (kontrol HP, browser, distribusi); D3 (eksekusi kode); D4 (akses LLM gratis); D5 (peta proyek); Rekomendasi; Pertanyaan terbuka; Lampiran sumber [1]–[61]
- decisions — `_bmad-output/lumynoid-decisions.md`, Visi; Keputusan K1–K18; Masih terbuka; Urutan berikutnya
- architecture — `_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md`, AD-1–AD-27; Consistency Conventions; Stack; Capability → Architecture Map; Deferred
- Projects — [Epic 8 Projects](tickets/epic-projects/epic-projects.md) dan [AD-27: kepemilikan workspace, konteks, dan penghapusan](architecture-lumynoid/architecture-lumynoid.md#ad-27--project-memiliki-workspace-percakapan-memiliki-riwayat).
- Paket Linux — [Epic 9: Instalasi paket Linux dari chat](tickets/epic-paket-linux/epic-paket-linux.md), prasyarat Rilis Publik v1; bukti penerimaan glibc ada di 9.7.

## Notes

- Assumption: "Selalu bisa dihubungi" di v1 berarti chat kapan saja saat app dibuka, dan tugas terjadwal berjalan saat app tertutup; menerima pesan masuk saat app tertutup baru datang bersama Telegram di v1.x (K6, riset Ringkasan eksekutif 2).
- Assumption: v1 dan MVP di catatan keputusan adalah rilis yang sama.
- Assumption: Onboarding pengecualian baterai dan panduan autostart per merek (riset Rek 2) masuk v1, karena tugas terjadwal (K2) bergantung padanya.
- Assumption: Model lokal untuk routing intent (riset Rek 5) tidak masuk v1; catatan keputusan tidak menyebutnya.
- Assumption: minSdk 29, targetSdk 37, ABI rilis arm64-v8a (architecture, Stack); dikonfirmasi di story 1.3 (rilis bertanda tangan) sebelum rilis pertama.
- Open question: Ukuran rootfs rilis, sumber unduhan, dan siklus hidup PRoot produksi di HP target. Menunggu Story 2.5. Spike 2.1 sudah membuktikan instalasi paket npm lokal di Samsung API 37.
- Open question: Model gratis mana yang andal untuk tool calling? Belum ada benchmark; perlu uji sendiri. Angka free tier Groq/Gemini hanya terlihat di console [38][61]. Menunggu: R12 dan preset provider di R2.
- Open question: Apakah app BYOK gratis wajib terdaftar sebagai PSE Komdigi?
- Open question: Lisensi open source Lumynoid belum dipilih; harus kompatibel dengan proot GPL-2.0 yang dibundel (architecture, Deferred). Menunggu: story 1.2, sebelum repo dibuat publik.
- Open question: Retensi dan ekspor riwayat chat belum ditetapkan; penyimpanan key dan larangan backup awan sudah di architecture AD-15, AD-25. Menunggu: sebelum epic-rilis-publik.
- Open question: Kebijakan `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` dan angka konsumsi baterai belum ditemukan. Menunggu: R6.
- Decision: 2026-11-14 — Urutan: slice dulu, lalu `bmad-architecture` di level initiative, lalu `bmad-ux` saat epic chat dan agent di-refine; alasannya risiko terbesar ada di sisi teknis dan komponen chat sudah ditetapkan K9.
- Decision: 2026-11-14 — Slicing: epic dipotong per kemampuan karena Lumynoid satu app Android (satu batas deploy); tujuh epic dalam urutan build di `tickets/tickets.toml`, setiap epic merilis ke GitHub Releases.
- Decision: 2026-11-14 — Fondasi platform adalah story pertama epic-chat-dan-provider, bukan epic tersendiri.
- Decision: 2026-11-14 — Keputusan bersama (kontrak harness dan registry tool, adapter provider, siklus hidup userland, model kartu, penyimpanan key) ditetapkan di architecture spine `bmad-architecture`, lalu dirujuk epic pemakainya.
- Decision: 2026-11-14 — Tabrakan kode dicegah lewat kontrak: epic 3 hanya memanggil task runner epic 2; epic 4 memiliki penyusunan konteks dengan titik sambung untuk epic 5 dan 6, yang karenanya menunggu epic 4.
- Decision: 2026-11-14 — Architecture spine `architecture-lumynoid.md` diadopsi sebagai companion; epic merujuk AD yang mengikatnya di References.
- Decision: 2026-11-14 — Replan (AD-2): epic-chat-dan-provider ikut membangun kerangka TaskRunner + AgentService tanpa tool, dan chat polos sudah lewat `TaskRunner.submit`; epic-agent-shell menambah loop tool call, registry, dan gerbang ke kerangka yang sama. Menggantikan "epic 3 hanya memanggil task runner epic 2": epic 3 memanggil TaskRunner yang kerangkanya dari epic 1 dan loop tool-nya dari epic 2. Alasan: mencegah epic 1 membangun jalur chat terpisah yang lalu dibongkar epic 2. Yang dibutuhkan tidak berubah, hanya cara mengirimnya.
- Decision: 2026-11-14 — Pencarian web v1 memakai DuckDuckGo HTML sebagai backend default tanpa key, setelah dibandingkan dengan SearXNG, Marginalia, Wikipedia, Brave, dan Tavily; rapuh karena bot challenge, tetapi `SearchPort` membuat penggantiannya murah.
- Decision: 2026-11-14 — Pertanyaan library agent dan aturan inklusi F-Droid ditutup oleh architecture AD-11 (adapter sendiri di atas Ktor, tanpa Koog/LangChain4j) dan AD-17 (stack sudah dicek lolos).
- Decision: 2026-11-14 — v1 hanya lewat APK unduhan manual di GitHub Releases; Google Play dan F-Droid di luar v1 (C14). Menggantikan pengajuan F-Droid di Done when dan epic-rilis-publik.
- Decision: 2026-11-14 — Verifikasi developer Android memakai akun developer Google milik pemilik proyek; application id `dev.lusalhi.lumynoid`. Keduanya bersama kunci tanda tangan didaftarkan di story fondasi epic-chat-dan-provider, karena nama package tidak bisa diubah setelah terbit.
- Decision: 2026-11-14 — Architecture spine diperbarui lewat `bmad-architecture`: application id, distribusi GitHub saja, kunci rilis dan verifikasi developer (AD-25), dependensi (AD-17), judul kartu dan deep-link (AD-10), serta konvensi identitas manifest, format angka/waktu, dan versi.
- Decision: 2026-11-14 — Verifikasi developer di Indonesia sejak 30 September 2026 baru berlaku untuk instal dari app store; unduhan langsung dari GitHub baru diperiksa saat rollout global 2027. Pendaftaran tetap dilakukan sebelum APK bertanda tangan pertama, termasuk pre-release `v0.x` (AD-25).
- Decision: 2026-11-14 — Bahasa UI v1 adalah Inggris; semua string di `strings.xml`, jadi terjemahan bisa menyusul.
- Decision: 2026-11-14 — Story epic-chat-dan-provider: story 1 tracer bullet, lisensi di story 1.2, kunci rilis dan verifikasi developer di story 1.3; menggantikan "story fondasi" dan "story hitl pertama" di Decision di atas. ContextAssembler versi naif dibangun story 1.7 (riwayat chat saja); AD-13 menunggu pembaruan lewat `bmad-architecture`.
- Decision: 2026-11-14 — Penanganan tool call kosong/rusak (AD-26) milik runner di epic-agent-shell; epic-hemat-kuota memegang retry karena limit lewat router.
- Decision: 2026-11-21 — Replan Epic 2 setelah PRoot lulus di Samsung API 37. Tahap awal R4 memakai satu APK dengan folder proyek biasa dan tool coding yang ditentukan aplikasi. Eksekusi kode pihak ketiga menunggu bukti perlindungan data privat dan egress. Epic skill memakai lifecycle userland dan gerbang tool dari Epic 2, lalu membuktikan perlindungan CLI skill sebelum mengaktifkannya. [Epic 2](tickets/epic-agent-shell/epic-agent-shell.md)
- Decision: 2026-11-21 — Desain fitur Projects disetujui: Project memiliki workspace dan instruksi bersama, Conversation memiliki konteks dan log sendiri. Chat biasa tetap ada. Implementasi terpisah dari penerimaan APK Epic 2 di Story 2.12.
- Decision: 2026-11-22 — Replan memasukkan Projects ke v1 sebagai R13 (K13). Pemilik menyetujui Epic 8 setelah rilis Epic 2 dan sebelum Tugas Terjadwal, Hemat Kuota, dan Rilis Publik. R1–R12, ID epic yang lama, dan Story 2.12 tetap.
- Decision: 2026-11-23 — Pemilik menghapus uji daya tahan 7 hari tugas terjadwal di Xiaomi dan Samsung dari Done when (sebelumnya Assumption usulan PO). Ketepatan waktu di HP yang agresif mematikan app tidak dibuktikan di v1; Epic 3 cukup membuktikan satu tugas tepat waktu dengan app tertutup di HP pemilik. Epic 3 dan Epic 4 dikerjakan paralel. [Epic 3](tickets/epic-tugas-terjadwal/epic-tugas-terjadwal.md)
- Decision: 2026-11-23 — Epic 3 dan Epic 4 dipecah jadi story (3.1–3.9, 4.1–4.7) dan keduanya `refined`. Di urutan build Epic 4 kini sebelum Epic 3 karena rilis 3.9 menunggu fallback tanpa tool dari 4.2; keduanya tetap dikerjakan paralel dan dirilis dalam satu APK (3.9 bersama 4.7).
- Decision: 2026-11-27 — Pengguna menyetujui akses internet publik tanpa daftar host untuk satu eksekusi CLI skill setelah kartu app disetujui. Batas file dan kredensial tetap ditegakkan; jalur CLI berkredensial tidak mendapat izin jaringan umum. Hanya Epic 6 yang berubah, bukan operasi coding Epic 2 atau browsing Epic 5.
- Decision: 2026-12-04 — Pemilik menetapkan CLI Linux arm64 musl dan glibc sebagai syarat rilis v1 (K14). Epic 9 membuktikan kedua lingkungan pada satu APK; Epic 7 menunggu bukti 9.7 dan mengulangnya pada kandidat v1. R4, R7, dan batas akses C8 tidak berubah. Pilihan lingkungan glibc serta penerapan lifecycle dan batas runtime (AD-14, AD-20, AD-27) perlu diuji di 9.1.
- Decision: 2026-12-05 — Koreksi cakupan: 6.6 tetap bagian dari rilis. K15 hanya mencabut kewajiban memasang `baw` secara offline; dukungan skill umum, isolasi sesi, aturan aksi keuangan, dan syarat Epic 9 tetap.
- Decision: 2026-12-05 — K16 menyederhanakan 6.6: pengguna menyetujui pemasangan sekali dan tidak mengulang konfirmasi untuk operasi baca-saja yang diizinkan selama sesi valid. Uji isolasi sesi tetap wajib di HP, tetapi bukan hasil dari runtime atau keyring tertentu.
- Decision: 2026-12-05 — K17 memberlakukan alur izin yang sederhana untuk semua skill Epic 6, bukan hanya `baw`. Izin pemasangan, operasi lokal, dan akses akun tidak membuka akses baru, internet umum, atau transaksi. Aturan browsing Epic 5 dan runtime proyek Epic 9 tidak berubah.
- Decision: 2026-12-05 — K18 membatalkan Story 6.6 dan mengeluarkan `baw` dari syarat Epic 6 dan rilis v1. Story 6.11 tetap membuktikan pemasangan dan izin skill umum; 6.8 mengulang uji pada APK rilis tanpa vendor dompet.
- Decision: 2026-12-06 — Pemilik memilih satu tag `main` dan satu APK bertanda tangan untuk Epic 3–6, menggantikan rencana tag terpisah untuk browsing dan skill. [4.7](tickets/epic-hemat-kuota/tickets/story-apk-epic-4-bertanda-tangan-lolos-uji-dua-key-gratis-di-hp-plan.md) menyiapkan kandidat gabungan dan rilisnya; pengujian kandidat dijalankan sebelum tag. Penerimaan HP 3.9, 4.7, 5.6, dan 6.8 tetap dicatat per tiket pada SHA-256 APK rilis yang sama. Cakupan fitur dan syarat Epic 9 serta v1 tidak berubah.
- Decision: 2026-12-06 — K19 menggantikan syarat musl pada K14: paket Linux pengguna hanya glibc arm64 (Debian stable); rootfs Alpine Epic 2 tetap untuk tool bawaan tanpa migrasi. Epic 9 membuktikan satu lingkungan pada satu APK; 9.7 tetap prasyarat Rilis Publik. Alasan: satu lingkungan menyederhanakan 9.1–9.7, dan image Debian slim arm64 terukur sekitar 30 MB terkompresi (belum diukur di HP). Binary musl statis tetap jalan di glibc. Risiko glibc di PRoot Android 15 (`set_robust_list`, seccomp) dicatat architecture dan diuji di 9.1. Persetujuan install, W^X, dan PRoot satu UID tanpa isolasi (2026-12-06) tidak berubah.
- Decision: 2026-12-07 — Pemilik memutuskan (Epic 9) Alpine dihapus sebelum kandidat 9.7: operasi bawaan Epic 2 (Node, npm, formatter) pindah ke lingkungan glibc Debian milik Epic 9 lewat story 9.8, dan rootfs Alpine dihapus dari app, build, rilis, dan cek. Menggantikan batas "tanpa migrasi" pada K19; requirement R1 dan R2 tidak berubah. Node 22 dan npm yang dipin dipertahankan, Node tidak tersalin ke tiap akar paket proyek, dan instalasi lama menghapus Alpine saat pembaruan. Skill runtime Epic 6 tetap di luar cakupan.
- Decision: 2026-12-07 — Tindak lanjut review PR #21, disetujui pemilik: C8 diselaraskan dengan keputusan 2026-12-06 (tanpa isolasi keamanan). Penolakan shell inline dibiarkan apa adanya dan tidak ditambal per celah; kartu persetujuan, yang menampilkan panggilan lengkap, adalah kendalinya.
- Decision: 2026-12-07 — Pemilik memilih menyamakan tampilan app dengan desain Wonder "Lumynoid — Monochrome + Pink" sebelum Rilis Publik, versi ringkas (R15, Epic 10): hanya fitur yang sudah ada. Menggantikan pilihan Material 3 bawaan 2026-11-14 di epic-chat-dan-provider; warna dinamis dimatikan. Desain Wonder mengisi tempat langkah `bmad-ux`.
- Decision: 2026-12-08 — Pemilik memutuskan app tidak membawa paket bawaan dan paket Linux dipasang di satu lingkungan bersama untuk semua proyek (R4, R13, R14, C8). Node 22, npm, `@lumynoid/json-tools`, `shell_npm_install`, `shell_run_script`, dan cek versi Node dihapus; rootfs Debian dan Node skill Epic 6 tetap. Hapus proyek tidak menghapus paket; paket dihapus lewat tool chat berkartu persetujuan tanpa layar Settings; instalasi per proyek lama dibuang saat pembaruan. Alasan: agent tidak bisa memakai Node 22 bawaan sehingga memasang Node kedua dari Debian (~493 MB), dan paket per proyek memaksa unduh ulang padahal pemisahannya hanya fungsional. Epic 9 dibuka lagi untuk 9.9–9.12. Architecture diperbarui pada hari yang sama: AD-28 baru dan AD-5, AD-20, AD-25, AD-27 diselaraskan.
- Decision: 2026-12-09 — Pemilik memutuskan skill menjadi folder Agent Skills biasa yang skrip dan CLI-nya berjalan lewat PRoot di lingkungan paket bersama dengan kartu eksekusi (R7, R8, C8). Jalur CLI terisolasi (Node Termux, `isolatedProcess`, broker egress skill), akun dan sesi skill, serta gerbang preview transaksi dihapus. Pengguna bisa meminta agent memasang skill dari chat; agent hanya mengusulkan dan pemasangan butuh Approve. Sumber: folder GitHub, arsip zip/.skill dan npm, pencarian skills.sh, marketplace Claude. Alasan: Epic 6 terlalu berpusat pada `baw` padahal skill CLI umum butuh skrip dan paket Linux; jalur terisolasi tidak bisa menulis workspace dan menambah runtime kedua. Epic 6 dibuka lagi untuk 6.12–6.16. Architecture AD-14, AD-20, AD-21, dan AD-28 usang; perbarui lewat `bmad-architecture` sebelum 6.12 dibangun.
- Decision: 2026-12-09 — Urutan Epic 6 sebelum Epic 9 di breakdown dipertahankan walau Epic 6 kini juga menunggu Epic 9. Ketergantungannya per story, bukan per epic: 9.1 memakai spike 6.2, sedangkan 6.13 memakai lingkungan paket bersama 9.9 yang sudah selesai. Memindahkan salah satu epic akan membalik konflik yang lain.
- Decision: 2026-12-09 — Lanjutan replan skill (R14): chat biasa mendapat tool paket dengan workspace sementara miliknya sendiri; paket pip dan npm dipasang per proyek atau global di lingkungan bersama sesuai pilihan pengguna di kartu; file folder skill yang disetujui dibaca tanpa kartu. Dibangun di Epic 6 (6.17, 6.18) karena didorong kebutuhan skill; Epic 9 tetap pemilik R14. AD-27 dan AD-28 ikut diperbarui lewat `bmad-architecture`.
- Decision: 2026-12-09 — Architecture diperbarui lewat `bmad-architecture` untuk replan skill: AD-20 satu jalur userland tanpa isolasi, AD-21 skill sebagai folder revisi dengan pemasangan dua langkah, AD-27 `WorkspaceScope` dengan workspace sementara chat biasa, AD-28 paket pip/npm, plus penyesuaian AD-5, AD-7, AD-9, AD-13, AD-14, AD-15, AD-16, AD-18, AD-23, AD-25.
- Decision: 2026-12-10 — Pemilik membalik keputusan "tidak ada shell bebas" (R4, R8, R16, C5, C6, C8). Agent mendapat tool bash untuk perintah apa pun di lingkungan paket bersama, di chat proyek dan chat biasa; tugas terjadwal tanpa shell; tanpa layar terminal (C2 tetap). Setiap perintah tampil di kartu, dengan opsi izinkan semua perintah di chat itu. Proses apa pun boleh berjalan di latar setelah giliran agent selesai, dengan log, Stop, dan pratinjau `localhost:<port>` di app. Tool bash menggantikan `shell_package_run` untuk model; kartu lama tetap tampil di riwayat. Dibangun di Epic 11 baru sebelum Epic 7, yang ditunda pemilik. Alasan: satu program per panggilan dengan batas waktu 900 detik tidak bisa menjalankan dev server.
- Assumption: "Chat ditutup" pada izin per chat (R8) berarti proses app berakhir: izin hanya hidup di memori, jadi hilang saat app dihentikan atau HP restart, dan tidak hilang hanya karena pengguna keluar dari layar chat.
- Note: 2026-12-10 — Architecture AD-20 dan AD-28 (tanpa shell bebas, `shell_package_run` satu program per panggilan) serta AD-22 (proses hidup hanya selama giliran) usang untuk R16; perbarui lewat `bmad-architecture` sebelum Epic 11 dibangun.
