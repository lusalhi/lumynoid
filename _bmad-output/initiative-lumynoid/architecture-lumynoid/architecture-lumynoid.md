---
name: 'Lumynoid v1'
type: architecture-spine
purpose: build-substrate
altitude: initiative
paradigm: 'hexagonal (ports & adapters) dengan event log single-writer'
scope: 'Seluruh app Android Lumynoid v1: semua epic di tickets.toml'
status: final
created: '2026-11-14'
updated: '2026-12-10'
binds: [R1, R2, R3, R4, R5, R6, R7, R8, R9, R10, R11, R12, R13, R14, R16, C1, C2, C3, C5, C6, C7, C8, C9, C11, C13, C14]
sources:
  - _bmad-output/initiative-lumynoid/initiative-lumynoid.md
  - _bmad-output/initiative-lumynoid/tickets/tickets.toml
  - _bmad-output/lumynoid-decisions.md
  - _bmad-output/research-lumynoid-android-agent/research-lumynoid-android-agent.md
---

# Architecture Spine — Lumynoid v1

## Design Paradigm

**Hexagonal (ports & adapters).** Inti agent (`:core`) adalah Kotlin murni tanpa `android.*`. Semua yang menyentuh dunia luar (LLM, shell, web, skill, alarm, penyimpanan, UI) adalah adapter di sekeliling port yang dideklarasikan `:core`. Setiap eksekusi tugas menghasilkan **event log** yang ditulis oleh satu penulis (TaskRunner), dan semua tampilan adalah proyeksi baca dari log itu.

| Lapisan | Modul Gradle | Isi |
| --- | --- | --- |
| Domain + port | `:core` | TaskRunner, loop agent, ToolRegistry, gerbang konfirmasi, ContextAssembler, TaskEvent, semua interface port |
| Adapter keluar | `:llm`, `:userland`, `:web`, `:skills`, `:scheduler`, `:data` | Provider LLM + router, proot, cari/baca web, Agent Skills, alarm, Room + blob + secret store |
| Adapter masuk + host | `:app` | Compose UI, kartu, AgentService (FGS), receiver alarm/boot, composition root |

```mermaid
graph TD
  app[":app (UI, AgentService, composition root)"]
  llm[":llm"]
  userland[":userland"]
  web[":web"]
  skills[":skills"]
  scheduler[":scheduler"]
  data[":data"]
  core[":core (Kotlin murni, semua port)"]
  app --> core
  app --> llm
  app --> userland
  app --> web
  app --> skills
  app --> scheduler
  app --> data
  llm --> core
  userland --> core
  web --> core
  skills --> core
  scheduler --> core
  data --> core
```

Panah berarti "boleh bergantung". `:web` dan `:skills` adalah batas logis yang kodenya kini ada di `:app` (web, resolver dan installer skill) dan `:core` + `:data` (katalog skill); resolver HTTP skill tinggal di `:app` bersama klien web sampai modul dipisah lewat perubahan spine. Adapter tidak saling bergantung. Kebutuhan lintas adapter dipenuhi lewat port di `:core` dan dirakit di `:app`.

## Invariants & Rules

### AD-1 — Batas hexagonal ditegakkan oleh modul

- **Binds:** all
- **Prevents:** loop agent tercampur Compose/Service sehingga epic 3 dan 4 harus mengubah loop epic 2; adapter saling memanggil langsung.
- **Rule:** `:core` tidak mengimpor `android.*`, `androidx.*`, Ktor, atau Room, dan diuji di JVM. Adapter hanya bergantung ke `:core`. Hanya `:app` yang merakit adapter, lewat composition root manual tanpa framework DI. Menambah dependensi di luar grafik di atas berarti mengubah spine.

### AD-2 — Satu jalur eksekusi: TaskRunner di AgentService

- **Binds:** R3, R4, R6, R13, R16, C5, epic-chat-dan-provider, epic-agent-shell, epic-projects, epic-tugas-terjadwal, epic-shell-bebas
- **Prevents:** epic 1 membangun jalur chat terpisah yang lalu dibongkar epic 2; scheduler memanggil LLM sendiri; UI memegang loop yang mati saat layar ditutup.
- **Rule:**
  - Setiap giliran LLM (chat polos, tugas agent, tugas terjadwal) masuk lewat `TaskRunner.submit`. Sampai Epic 2, `TaskRequest` membawa `workspaceId`; sejak Projects, pemanggil hanya menentukan percakapan, dan runner memperoleh scope workspace dari AD-27.
  - TaskRunner di-host `AgentService` (FGS `specialUse`) yang berjalan di proses utama app. Service ini naik ke foreground dan memegang partial wake lock selama ada tugas `RUNNING` atau proses latar `RUNNING` (AD-29), lalu berhenti saat keduanya tidak ada.
  - UI dan scheduler tidak pernah memanggil `LlmPort`. Satu-satunya pengecualian adalah `ProviderAdminPort` (AD-23).
  - epic-chat-dan-provider membangun kerangka TaskRunner dan AgentService tanpa tool; epic-agent-shell menambah tool dan gerbang ke kerangka yang sama.

### AD-3 — Satu tugas berjalan sekaligus

- **Binds:** R4, R6, R7, R16, C6, epic-agent-shell, epic-tugas-terjadwal, epic-shell-bebas
- **Prevents:** dua tugas menjalankan userland paralel dan menabrak phantom process killer (32 proses anak seluruh perangkat) serta batas memori Android 17; dua tugas menulis workspace yang sama. Proses latar dibatasi terpisah oleh AD-29.
- **Rule:** Maksimal satu tugas berstatus `RUNNING`, dengan antrean FIFO. Status tugas: `QUEUED → RUNNING → (AWAITING_APPROVAL ↔ QUEUED) → FINISHED | FAILED | CANCELLED`. Status `AWAITING_APPROVAL` tidak memegang slot (AD-22). Tidak ada jalur eksekusi tugas paralel. Proses latar (AD-29) bukan tugas: tidak memegang slot dan berjalan bersamaan dengan tugas, dibatasi jumlahnya oleh AD-29.

### AD-4 — Event log single-writer adalah sumber kebenaran tugas

- **Binds:** R3, R4, R6, R8, R9, R11, semua epic
- **Prevents:** hasil tugas terjadwal ditulis ke percakapan dengan bentuk berbeda; log aksi menyimpang dari kartu.
- **Rule:**
  - Eksekusi menghasilkan `TaskEvent` bertipe yang di-append **hanya oleh TaskRunner**.
  - Transkrip, kartu aktivitas, kartu konfirmasi, log aksi (R9), dan notifikasi hasil adalah proyeksi baca dari event log.
  - Event bersifat append-only. Kode agent tidak pernah mengubah atau menghapusnya. Pengguna dapat menghapus percakapan beserta event dan blob-nya. Hingga Projects diterapkan, workspace milik percakapan ikut terhapus; setelahnya penghapusan workspace mengikuti AD-27.
  - Delta streaming tidak dipersist (hot `StateFlow`); event persisten adalah batas tahan-crash.
  - Status provider dan kuota bukan bagian dari event log (AD-23).

### AD-5 — Satu pemilik tulis per entitas

- **Binds:** all
- **Prevents:** dua epic menulis tabel yang sama, mis. scheduler dan runner sama-sama menulis percakapan.
- **Rule:** Hanya pemilik yang memanggil operasi tulis port repositori entitasnya (AD-19). Modul lain membaca lewat port baca.

| Entitas | Pemilik tulis (modul / epic) |
| --- | --- |
| Conversation, Task, TaskEvent, EventBlob | `:core` TaskRunner + ConversationPort / epic-agent-shell (skema awal epic-chat-dan-provider) |
| Project, instruksi, status penghapusan | `:core` ProjectPort / implementasi `:data` / epic-projects |
| Keanggotaan Conversation pada Project | `:core` ConversationPort / implementasi `:data` / epic-projects |
| ProviderConfig, ModelProfile | `:llm` / epic-chat-dan-provider |
| Secret | `SecretPort` (impl `:data`) / epic-chat-dan-provider |
| RouterState (rotasi, cooldown, sisa kuota) | `:llm` LlmRouter / epic-hemat-kuota |
| ScheduledTask | `:scheduler` / epic-tugas-terjadwal |
| InstalledSkill, rencana pemasangan skill, salinan tak berubah per revisi beserta manifest | pemilik skill: `:core` SkillCatalog + `:data` / epic-skill-pihak-ketiga |
| Rootfs, workspace proyek, workspace sementara chat biasa, salinan kerja skill di `/skills` (sekali pakai per userland) | `:userland` / epic-agent-shell, epic-projects, epic-skill-pihak-ketiga |
| Lingkungan paket Linux bersama (AD-28) | `:userland` / epic-paket-linux |
| Registri proses latar dan log-nya (AD-29) | `:userland` / epic-shell-bebas |
| Izin shell per percakapan (AD-7, AD-29), di memori | `:core` TaskRunner / epic-shell-bebas |

### AD-6 — Kontrak tool dan registry

- **Binds:** R4, R5, R6, R7, R16, epic-agent-shell, epic-browsing-web, epic-skill-pihak-ketiga, epic-tugas-terjadwal, epic-shell-bebas
- **Prevents:** tiap epic mengekspos tool ke LLM dengan caranya sendiri; nama tool ditolak provider; daftar tool berubah di tengah tugas.
- **Rule:**
  - Setiap tool mengimplementasikan `Tool { name; description; inputSchema: JsonObject; assess(args): RiskAssessment; describe(args): UiText; suspend execute(args, ctx): ToolOutcome }`.
  - Nama tool cocok dengan `^[a-z][a-z0-9_]{0,63}$` dan memakai prefiks pemilik: `shell_`, `web_`, `skill_`, `schedule_`.
  - Adapter mendaftarkan tool lewat `ToolProvider`. Registry adalah satu-satunya sumber daftar tool di `LlmRequest`.
  - TaskRunner mengambil snapshot registry saat tugas mulai dan memakainya sampai tugas selesai. Tugas berorigin `SCHEDULED` tidak mendapat tool `schedule_*`, `shell_exec`, atau `shell_process_*` (AD-29).
  - `ToolOutcome` membawa output penuh, metadata kartu (target, exit code, path artefak, sumber URL), dan `truncationHint`. Tool tidak memotong outputnya sendiri, kecuali output perintah shell yang dibatasi AD-29.

### AD-7 — Gerbang konfirmasi milik runner, default-deny

- **Binds:** R7, R8, R10, R16, epic-agent-shell, epic-browsing-web, epic-skill-pihak-ketiga, epic-tugas-terjadwal, epic-shell-bebas
- **Prevents:** tool yang lupa meminta konfirmasi; LLM atau output tool mengklaim aksinya aman; tugas terjadwal mengeksekusi aksi berisiko tanpa pengguna; injeksi menanam tugas permanen.
- **Rule:**
  - Sebelum `execute`, runner memanggil `tool.assess(args)`. Penilaian ini kode deterministik yang hanya membaca args dan state app, tidak pernah klaim LLM.
  - `RiskClass ∈ {READ_ONLY, LOCAL_WRITE, DESTRUCTIVE, FINANCIAL, EGRESS, PERSISTENT}`, plus putusan `DENIED`.
  - Empat kelas terakhir (`DESTRUCTIVE`, `FINANCIAL`, `EGRESS`, `PERSISTENT`) memancarkan `ApprovalRequested`, dan tugas masuk `AWAITING_APPROVAL` (AD-22) sampai `ApprovalResolved` datang dari kartu app.
  - Args yang tidak bisa dinilai diperlakukan butuh konfirmasi. Heuristik berbasis teks (mis. teks perintah) hanya boleh menaikkan kelas risiko, tidak pernah menurunkannya.
  - `FINANCIAL` tetap sebagai nilai tersimpan agar event lama terbaca (AD-19); v1 tidak punya tool yang menghasilkannya sejak keputusan 2026-12-09. Konvensi format jumlah `FINANCIAL` hanya berlaku bila produser baru ditambah lewat perubahan spine.
  - Persetujuan berlaku per panggilan. Satu-satunya pengecualian adalah izin shell per percakapan (AD-29): hanya untuk `shell_exec` dan `shell_process_start` di percakapan itu, disimpan runner di memori, dan tidak pernah untuk tool lain atau tugas `SCHEDULED`. Tidak ada "selalu izinkan" lain.
  - Setiap approval kedaluwarsa setelah `APPROVAL_TTL = 12 jam`, lalu tugas berakhir `TaskFailed(APPROVAL_EXPIRED)`.
  - `schedule_create` dan `schedule_update` berkelas `PERSISTENT`; kartunya menampilkan teks input tugas secara penuh.

### AD-8 — Konten tool dan web adalah data

- **Binds:** R5, R7, R10
- **Prevents:** instruksi di halaman web atau output tool diperlakukan sebagai perintah.
- **Rule:** Output tool, isi halaman, dan output skill masuk konteks hanya sebagai pesan role `tool` dengan penanda asal. Runner bertindak hanya atas `tool_calls` terstruktur dari LLM dan tidak pernah mem-parse teks output untuk mencari instruksi.

### AD-9 — Jalur egress lewat URL dan tampilan ditutup

- **Binds:** R5, R8, R10, epic-browsing-web, epic-chat-dan-provider
- **Prevents:** eksfiltrasi data lewat URL buatan injeksi, redirect, atau render markdown.
- **Rule:**
  - `web_read` dinilai `READ_ONLY` hanya untuk URL yang **persis sama** dengan URL yang diketik pengguna atau yang dikembalikan `web_search` dalam tugas yang sama. URL lain, termasuk tautan yang ditemukan di dalam halaman, dinilai `EGRESS`.
  - Setiap hop redirect dinilai ulang dengan aturan yang sama.
  - Markdown asisten tidak me-render HTML mentah dan tidak mengambil gambar remote otomatis; gambar remote tampil sebagai tautan.
  - Setiap tautan keluar yang diketuk pengguna dibuka lewat dialog app yang menampilkan URL penuh.
  - Teks query `web_search` dikirim hanya ke backend pencarian yang dikonfigurasi. Query nama skill dikirim hanya lewat `skill_search` ke skills.sh (`EGRESS`, AD-21).

### AD-10 — Kartu hanya dari event bertipe

- **Binds:** R4, R8, R9, R11, R16, C2, C9
- **Prevents:** teks LLM tampil menyerupai kartu konfirmasi/aktivitas; persetujuan diberikan di luar kartu; judul kartu lama rusak setelah update APK; halaman web atau app lain membuka kartu approval.
- **Rule:**
  - `ActivityCard`, `ApprovalCard`, dan `PreviewCard` adalah komponen Compose yang dirender hanya dari `TaskEvent` bertipe. Teks LLM hanya muncul di bubble markdown, yang tidak bisa menghasilkan komponen kartu.
  - Judul kartu berasal dari `tool.describe(args)`, yaitu kalimat awam dari `strings.xml`. Perintah mentah dan nilai args tampil sebagai field data berlabel di bagian detail yang bisa dibuka.
  - `UiText` di `:core` adalah `UiText(key: String, args: Map<String, UiArg>)` dengan `key` stabil (mis. `card.shell.exec`). Event menyimpan `key` + args, tidak pernah teks jadi atau id `R`. Judul kartu dan notifikasi di-resolve saat render oleh satu registry di `:app`; key yang tidak dikenal tampil sebagai judul generik plus field data mentah, tidak pernah crash.
  - Notifikasi tidak membawa tombol setujui atau tolak; notifikasi hanya membuka kartu di app lewat deep-link. Satu-satunya aksi notifikasi adalah Stop semua proses latar (AD-29).
  - Deep-link berarti `PendingIntent` eksplisit (`FLAG_IMMUTABLE`) ke satu activity `:app` dengan target bertipe `{taskId, eventId}`, dibuat oleh satu helper di `:app`. v1 tidak mendaftarkan intent-filter skema kustom atau http yang diekspor.

### AD-11 — Port LLM dengan model pesan dan error milik sendiri

- **Binds:** R2, R3, R12, C11, epic-chat-dan-provider, epic-hemat-kuota
- **Prevents:** tipe vendor bocor ke `:core`; tiap adapter menangani limit dan tool call rusak dengan caranya sendiri.
- **Rule:**
  - Antarmukanya `LlmPort.stream(LlmRequest): Flow<LlmChunk>`. Varian `LlmChunk` adalah `Routed(providerId, modelId)`, `TextDelta`, `ToolCallDelta`, `Usage`, dan `Done`.
  - Model pesan internal: `system | user | assistant | tool`, dengan `ToolCall{id, name, argsJson}`. Id ToolCall dibuat runner, dan adapter memetakannya ke id vendor per request.
  - Ada dua adapter wire, OpenAI Chat Completions-compatible dan Anthropic Messages, yang ditulis langsung di atas Ktor + kotlinx.serialization tanpa SDK vendor atau framework agent.
  - Kegagalan dinormalisasi ke `LlmError {RateLimited(retryAfter), QuotaExhausted, AuthFailed, ToolsUnsupported, MalformedToolCall, Network, Server}`. Tool call kosong dan args yang tidak bisa di-parse adalah `MalformedToolCall`.

### AD-12 — Rotasi dan filter model sebagai decorator LlmPort

- **Binds:** R12, epic-chat-dan-provider, epic-hemat-kuota
- **Prevents:** logika rotasi masuk ke loop agent atau layar chat; provider berganti di tengah jawaban.
- **Rule:**
  - `LlmRouter` di `:llm` mengimplementasikan `LlmPort` dan membungkus adapter provider. epic-chat-dan-provider mengirim router pass-through untuk satu provider.
  - epic-hemat-kuota mengisi rotasi, filter `ModelProfile.supportsTools` untuk request yang membawa tool, dan pembaruan `RouterState`, tanpa menyentuh TaskRunner.
  - Router hanya boleh berpindah provider sebelum `TextDelta`/`ToolCallDelta` pertama keluar, lalu mengumumkan pilihannya lewat `LlmChunk.Routed`. Runner mencatatnya sebagai `TaskEvent.ProviderSwitched`.

### AD-13 — Penyusunan konteks lewat contributor

- **Binds:** R5, R7, R9, R12, R13, epic-agent-shell, epic-projects, epic-hemat-kuota, epic-browsing-web, epic-skill-pihak-ketiga
- **Prevents:** epic 5 dan 6 memotong atau menyisipkan konteks dengan caranya sendiri; pemangkasan memisahkan pasangan tool call/result sehingga provider menolak request; log aksi ikut terpangkas.
- **Rule:**
  - `ContextAssembler` di `:core` menyusun setiap `LlmRequest` dari event log percakapan tugas. Versi awal dibuat di Story 1.7; Epic Projects menambah instruksi proyek ke jalur itu tanpa menunggu pemangkasan (AD-27).
  - Epic Hemat Kuota memiliki pemangkasan dan memperkenalkan `ContextContributor` dengan dua kelas:
    - `Pinned`: system prompt, indeks skill terpasang (AD-21), dan instruksi proyek setelah AD-27. Tidak dipangkas, tetapi dibatasi budget.
    - `Trimmable`: riwayat dan output tool, dipangkas menurut `TruncationPolicy` per `truncationHint`.
  - Unit pemangkasan adalah giliran utuh: `AssistantMessage` beserta semua `ToolCallRequested` dan `ToolResult` pasangannya.
  - Pemangkasan hanya berlaku untuk konteks; event log selalu menyimpan output penuh.

### AD-14 — Siklus hidup userland terikat tugas

- **Binds:** R4, R7, R11, R16, C6, C7, C8, epic-agent-shell, epic-skill-pihak-ketiga, epic-shell-bebas
- **Prevents:** proses Linux hidup di luar tugas tanpa registri dan siklus AD-29; tiap epic memanggil proot dengan caranya sendiri; skill membawa runtime kedua di luar PRoot; pelanggaran W^X.
- **Rule:**
  - Semua eksekusi Linux, termasuk skrip dan CLI skill, lewat `Userland.exec(cmd, cwd, env, timeout)` di `:userland` dengan satu profil; proses latar (AD-29) memakai profil yang sama lewat `Userland.start`. App tidak membawa runtime eksekusi lain (keputusan 2026-12-09).
  - Binary proot dan loader dikirim sebagai `.so` di `jniLibs/arm64-v8a`, diekstrak saat instal (`useLegacyPackaging = true`), lalu dieksekusi dari `nativeLibraryDir`. Binary di rootfs hanya berjalan lewat loader proot. Tidak ada `execve` langsung terhadap file di direktori yang bisa ditulis app.
  - Rootfs diunduh saat pertama dipakai ke folder berversi di `filesDir` dan diverifikasi dengan checksum yang tertanam di build.
  - Userland dinyalakan lazy saat tool shell pertama dalam tugas. Saat tugas selesai, gagal, dibatalkan, atau masuk `AWAITING_APPROVAL`, sesi userland tugas itu dimatikan beserta semua proses anaknya. Proses latar AD-29 punya sesi PRoot sendiri yang tidak terikat tugas; hanya siklus AD-29 yang menghentikannya.

### AD-15 — Secret tidak pernah keluar dari konsumennya

- **Binds:** R1, R2, R7, C1
- **Prevents:** API key atau kredensial skill bocor ke event log, konteks LLM, shell, atau backup.
- **Rule:**
  - API key dan key backend pencarian disimpan lewat `SecretPort`: dideklarasikan di `:core`, diimplementasikan di `:data` dengan AES-GCM memakai kunci Android Keystore yang non-exportable, dan disimpan terpisah dari Room.
  - Modul lain hanya memegang `SecretRef`. Yang boleh mendekripsi hanya `:llm` dan `:web`.
  - Secret tidak pernah masuk `TaskEvent`, log, konteks LLM, atau env userland.
  - App tidak menyimpan, meminta, atau menyuntikkan kredensial untuk skill (keputusan 2026-12-09). Kredensial yang dipakai program pihak ketiga dikelola program itu sendiri di workspace atau lingkungan paket, tanpa perlindungan dari app (C8).

### AD-16 — Penjadwalan lewat SchedulerPort, eksekusi lewat TaskRunner

- **Binds:** R6, epic-tugas-terjadwal
- **Prevents:** tugas dari chat dan dari layar disimpan dengan bentuk berbeda; scheduler mengubah loop; alarm hilang setelah update atau saat izin dicabut; run ganda.
- **Rule:**
  - Tugas terjadwal dibuat hanya lewat `SchedulerPort.create()`, baik dari layar maupun dari tool `schedule_create` (berkelas `PERSISTENT`).
  - `ScheduledTask.schedule` adalah sealed `Once | Daily | Weekly` dalam waktu lokal + `zoneId`. Setiap tugas terjadwal memiliki percakapan hasil khusus. Dari chat proyek, percakapan hasil menjadi anggota proyek asal; dari chat biasa tetap tanpa proyek dan memakai `ChatScratch` percakapan hasil itu (AD-27). Untuk jadwal yang dibuat dari layar, proyek ditentukan oleh pilihan pengguna atau tidak ada. Workspace selalu di-resolve lewat AD-27.
  - Alurnya: exact alarm → receiver → `AgentService` → `TaskRunner.submit(origin = SCHEDULED(scheduleId), runKey = scheduleId + fireTime)`. `runKey` yang sama tidak pernah dieksekusi dua kali.
  - Alarm berikutnya dihitung saat fire. Alarm dipasang ulang pada `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET`, `TIMEZONE_CHANGED`, dan `SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`.
  - Jadwal yang terlewat (HP mati, alarm terlambat) mendapat paling banyak satu run susulan.
  - Epic Tugas Terjadwal menghapus jadwal proyek dan membatalkan alarmnya sebelum data proyek dibersihkan. Pembuatan jadwal dan pemasangan ulang alarm memakai gerbang lifecycle target (AD-27), sehingga tidak bisa lolos setelah penghapusan dimulai. Fire memeriksa jadwal masih ada dan target aktif saat runner menerima tugas. Percakapan hasil tidak bisa dihapus sendiri selama masih dirujuk jadwal.

### AD-17 — Dependensi bebas, tanpa layanan Google

- **Binds:** all, C1
- **Prevents:** satu epic menarik library non-free, layanan Google, atau binary prebuilt yang mengirim data ke pihak ketiga, melanggar kewajiban source GPL proot, atau masuk lewat dependensi transitif tanpa terlihat di PR.
- **Rule:**
  - Dilarang memakai Google Play Services, Firebase/FCM, ML Kit, analytics, atau crash reporter yang mengirim ke jaringan.
  - Hanya dependensi berlisensi OSI dari Maven Central atau Google Maven yang boleh dipakai. Kode native (proot, loader) dibangun dari source yang di-pin di CI, bukan di-commit sebagai prebuilt.
  - CI memeriksa classpath runtime rilis yang sudah di-resolve, termasuk transitif, dan gagal bila ada grup `com.google.android.gms`, `com.google.firebase`, `com.google.mlkit`, atau `com.google.android.play`, atau dependensi tanpa lisensi OSI. Stack di spine ini sudah lolos.
  - `.so` dari AAR Maven boleh bila berlisensi OSI, arm64-v8a, dan 16 KB-aligned (dicek CI).

### AD-18 — Preview adalah sandbox offline

- **Binds:** R11, R13, R16, epic-agent-shell, epic-projects, epic-shell-bebas
- **Prevents:** HTML hasil kerja agent menjadi jalur egress atau membaca file di luar workspace.
- **Rule:**
  - WebView preview memuat file workspace hanya lewat `WebViewAssetLoader`, dengan `shouldInterceptRequest` deny-all untuk semua request lain dan `setBlockNetworkLoads(true)`.
  - Navigasi keluar diblok dan tidak pernah diserahkan ke app lain. Akses file dan content dimatikan, dan CSP yang melarang koneksi jaringan disuntikkan.
  - JavaScript mati secara default dan hanya dinyalakan pengguna per preview dari kartu.
  - Path di-resolve kanonik dan harus berada di dalam workspace; symlink yang keluar dari workspace ditolak. File non-HTML dipratinjau oleh viewer di dalam app.
  - Setelah Projects, setiap preview baru memverifikasi event artefak terhadap percakapan asal dan memperoleh workspace dari keanggotaan yang tersimpan, atau dari workspace sementara milik chat biasa itu (AD-27). Workspace yang sudah tidak aktif atau tidak dapat di-resolve tidak boleh dibaca; ID workspace dari pemanggil tidak menjadi otoritas.
  - Aturan di atas berlaku untuk pratinjau file. Pratinjau server lokal adalah jenis terpisah dengan aturannya sendiri di AD-29. Pratinjau file tetap di proses `:preview` yang menolak `INTERNET`; izin itu tidak pernah dilepas untuk pratinjau server lokal.

### AD-19 — Persistensi tunggal dengan migrasi wajib

- **Binds:** all, epic-chat-dan-provider, epic-tugas-terjadwal, epic-hemat-kuota, epic-skill-pihak-ketiga
- **Prevents:** pemilik di AD-5 tidak punya jalur tulis yang sah; epic 3 dan 4 yang berjalan paralel bertabrakan nomor versi DB; data pengguna hilang saat update antar-rilis epic; event lama atau baru tidak bisa dibaca; baris besar membuat proyeksi crash.
- **Rule:**
  - Hanya ada satu `RoomDatabase` di `:data`, di balik port repositori yang dideklarasikan `:core`.
  - `exportSchema` di-commit ke repo. Setiap kenaikan versi punya `Migration` eksplisit yang diuji dengan `MigrationTestHelper`. Destructive fallback dilarang di build release. CI menolak dua PR yang mengklaim nomor versi DB yang sama.
  - `TaskEvent` disimpan sebagai JSON bervesi. Subtipe yang tidak dikenal di-decode menjadi `TaskEvent.Unknown` dan tidak pernah membuat crash.
  - Payload event di atas 256 KB disimpan sebagai blob file milik `:data` (`EventBlobRef{id, size, sha256}`); event menyimpan referensinya plus potongan awal.

### AD-20 — Userland satu jalur, tanpa isolasi keamanan

- **Binds:** R4, R7, R8, R10, R14, R16, C8, epic-agent-shell, epic-paket-linux, epic-skill-pihak-ketiga, epic-shell-bebas
- **Prevents:** skill, paket, dan shell memakai dua jalur eksekusi dengan aturan persetujuan berbeda; kartu yang menyembunyikan apa yang dijalankan; pengguna mengira PRoot adalah batas keamanan.
- **Rule:**
  - Jalur `SHELL` menjalankan perintah bash bebas (bentuk eksekusi di AD-29) dari lingkungan paket bersama (AD-28) lewat `shell_exec` atau sebagai proses latar (AD-29), dengan workspace tugas di `/workspace` (workspace proyek, atau workspace sementara chat biasa, AD-27) dan folder skill terpasang di `/skills/<id>` (AD-21). Tidak ada operasi bawaan app di jalur itu (keputusan pemilik 2026-12-10, menggantikan "satu program per panggilan, tanpa shell bebas").
  - Kartu eksekusi per perintah menampilkan perintah lengkap, folder kerja, dan scope workspace; izin shell per percakapan (AD-7, AD-29) menggantikan kartu untuk perintah berikutnya di percakapan itu. Kartu ini adalah persetujuan untuk aksi merusak, aksi keuangan, dan pengiriman data keluar yang dilakukan program, termasuk skrip skill; tidak ada preview transaksi, izin per host, atau jalur terautentikasi khusus skill.
  - Keputusan pemilik 2026-12-06 dan 2026-12-09: jalur ini berjalan lewat PRoot satu UID **tanpa isolasi keamanan**. Program dapat menjangkau data privat app, workspace lain, folder skill, dan jaringan; pemisahan workspace di AD-27 berlaku untuk tool app, bukan untuk program. Secret tetap tidak masuk env userland (AD-15).

### AD-21 — Skill adalah folder revisi yang disetujui pengguna

- **Binds:** R7, R8, R10, R14, R16, epic-skill-pihak-ketiga, epic-hemat-kuota, epic-agent-shell, epic-shell-bebas
- **Prevents:** agent memasang skill tanpa kartu; layar Skills dan tool model memakai dua jalur instalasi; unduhan dari URL buatan model sebelum kartu; persetujuan lama dipakai untuk isi yang berubah; skrip atau prompt injection mengubah instruksi dan referensi yang dibaca tugas berikutnya; instruksi skill membengkak di konteks.
- **Rule:**
  - Skill adalah folder Agent Skills (`SKILL.md`, skrip, referensi, aset). Revisi diidentifikasi oleh digest manifest (path, ukuran, sha256 per file) dalam satu bentuk kanonik untuk semua sumber: folder skill dinormalkan ke akar yang memuat `SKILL.md` (prefiks `package/` npm dan folder puncak `.skill` dibuang), path relatif bergaris miring maju diurutkan, isi file dihash apa adanya, bit eksekusi dicatat, dan `__pycache__`, `node_modules`, `*.pyc`, `.DS_Store` dikecualikan. Persetujuan mengikat digest itu; artefak berbeda butuh kartu baru.
  - Pemasangan dua langkah pada satu rekaman rencana milik pemilik skill (AD-5). (1) `skill_install_plan(locator)` mengunduh dan memeriksa artefak ke staging, lalu menghasilkan rencana yang mengikat sumber konkret dan digest manifest. Unduhan ini dinilai seperti AD-9: `READ_ONLY` hanya bila locator persis sama dengan link atau nama yang diketik pengguna, atau kandidat yang dikembalikan resolver yang disetujui dalam tugas yang sama, dan host-nya termasuk sumber konkret di bawah; selain itu `EGRESS` dengan host yang ditampilkan. (2) `skill_install(planDigest)` berkelas `PERSISTENT` dengan kartu dari rencana tersimpan yang menampilkan sumber, revisi, dan isi folder; saat dieksekusi ia memasang tepat digest itu lewat `SkillInstallPort`. Layar Skills memakai rencana dan kartu yang sama lewat `TaskRunner` (AD-23; jalur kode saat ini `TaskRunner.submitSkillInstall`), satu key kartu `card.skill.install`.
  - Sumber konkret: folder GitHub yang dikunci ke commit SHA saat diperiksa, arsip zip/.skill, dan arsip npm, lokal atau HTTPS. skills.sh dan marketplace Claude hanya resolver ke sumber konkret itu. Dari marketplace, skill sebuah entri plugin adalah folder yang akan dimuat Claude Code untuk entri itu: `skills/` bawaan plus path `skills` di manifest, atau tepat daftar `skills` entri bila sumbernya akar marketplace, atau `SKILL.md` di akar plugin. Sumber `github` dan `git-subdir` di GitHub dipetakan ke folder GitHub; sumber lain ditolak dengan alasan. Hook, command, server MCP, dan agent plugin tidak dipasang. Query nama skill dikirim hanya lewat tool `skill_search` ke skills.sh sebagai tujuan tetap resolver, berkelas `EGRESS` dengan kartu yang menampilkan query dan tujuan; fallback memakai `web_search` biasa (AD-9).
  - Pemeriksaan rencana menegakkan batas ukuran dan jumlah file, path kanonik, dan menolak symlink yang keluar dari folder. Tidak ada skrip lifecycle npm atau perintah yang dijalankan saat instalasi.
  - Pemilik skill menyimpan revisi yang disetujui sebagai salinan tak berubah beserta manifest-nya. Salinan ini tidak pernah di-mount ke PRoot dan hanya ditulis saat pemasangan dan penghapusan.
  - Saat userland dinyalakan, `:userland` membangun salinan kerja tiap skill terpasang dari salinan tak berubah, yang ditemukannya lewat `SkillFolderPort` di `:core` (diimplementasikan pemilik skill), dan me-mount-nya di `/skills/<id>` dengan akses tulis (pilihan pemilik 2026-12-09). Salinan kerja boleh berubah dan dibuang saat sesi pemiliknya berakhir: akhir sesi tugas (AD-14) atau berhentinya proses latar (AD-29); perubahan tidak pernah kembali ke salinan tak berubah. `/skills` tidak pernah menjadi target instalasi paket. Skill yang terpasang sebelum keputusan ini dimigrasikan sekali ke salinan tak berubah beserta manifest dari file yang tersimpan, tanpa unduhan ulang.
  - `Pinned` (AD-13) hanya memuat indeks skill terpasang (nama, deskripsi dari frontmatter, path `/skills/<id>`) dalam budget total. Isi `SKILL.md` dan file lain dibaca saat dibutuhkan lewat tool `skill_read` (`READ_ONLY`), hanya dari salinan tak berubah dengan hash yang cocok dengan manifest; isinya data (AD-8). Batas ukuran `SKILL.md` adalah batas folder, bukan batas konteks.
  - Skrip dan CLI skill dijalankan hanya lewat tool shell (AD-20, AD-29) dengan kartu per perintah atau izin shell per percakapan. Tidak ada `skill_run`, `SkillPolicy`, atau gerbang `FINANCIAL` khusus skill.

### AD-22 — Siklus approval dan pemulihan crash

- **Binds:** R6, R8, R16, epic-agent-shell, epic-tugas-terjadwal, epic-shell-bebas
- **Prevents:** approval tugas terjadwal jam 03.00 memblok semua chat sampai pagi; FGS dan userland hidup berjam-jam menunggu; crash membuat transaksi dijalankan dua kali.
- **Rule:**
  - Menunggu approval adalah status `AWAITING_APPROVAL` yang tersimpan. Status ini melepas slot antrean dan mematikan sesi userland tugas itu (bukan proses latar, AD-29), dan FGS berhenti bila tidak ada tugas `RUNNING` dan tidak ada proses latar.
  - Begitu disetujui, tugas kembali `QUEUED` di depan antrean.
  - Saat app start, tugas yang belum punya event terminal ditutup dengan `TaskFailed(INTERRUPTED)`. ToolCall yang belum punya `ToolResult` tidak pernah dijalankan ulang otomatis. Proses latar tidak dipulihkan (AD-29).
  - `TaskRunner.cancel(taskId)` adalah satu-satunya jalur pembatalan.

### AD-23 — Port tulis bernama, asal pesan, dan sumber kuota

- **Binds:** R2, R3, R6, R12, R16, epic-chat-dan-provider, epic-tugas-terjadwal, epic-hemat-kuota, epic-shell-bebas
- **Prevents:** layar pengaturan dan jadwal menulis langsung ke DB; tes koneksi melanggar AD-2; dua sumber angka kuota; teks buatan model diperlakukan sebagai pesan pengguna.
- **Rule:**
  - UI menulis hanya lewat port bernama: `TaskRunner.submit/cancel`, `ApprovalPort.resolve`, `ConversationPort` (buat, ubah nama, hapus), `SchedulerPort`, `ProviderAdminPort {save, testConnection, listModels, fetchQuota}`, `SkillInstallPort` (rencana dan pemasangan skill, AD-21), `BackgroundProcessPort` (proses latar, AD-29), `ApprovalPort.revokeConversationGrant` (AD-29), `SecretPort`, dan `ProjectPort` saat fitur Projects diterapkan (AD-27).
  - `UserMessage` mencatat origin: `USER` atau `SCHEDULE(scheduleId)`.
  - `RouterState`, yang diekspos `:llm` sebagai `Flow`, adalah satu-satunya sumber indikator kuota dan status provider.
  - `workspaceId` dan `conversationId` adalah identitas logis yang berbeda. Sebelum Projects, chat pengguna memakai nilainya yang sama; setelah Projects, scope workspace ditentukan oleh AD-27.

### AD-24 — Batas izin dan batas produk

- **Binds:** C2, C3, C13, all
- **Prevents:** sebuah epic menambah izin yang membuka kontrol app lain atau melanggar visi orang awam (C3); kode LGPL Operit tersalin masuk.
- **Rule:**
  - Izin manifest dibatasi allowlist: `INTERNET`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`, `WAKE_LOCK`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, dan `ACCESS_LOCAL_NETWORK` (diminta runtime hanya saat pengguna mengisi host LAN).
  - Dilarang: layanan Accessibility, `SYSTEM_ALERT_WINDOW`, `QUERY_ALL_PACKAGES`, Shizuku, dan MediaProjection.
  - UI tidak pernah menampilkan terminal interaktif. Daftar proses latar dengan status, potongan log baca-saja, dan tombol Stop (AD-29) bukan terminal.
  - Kode Operit tidak disalin; Operit hanya rujukan bacaan.

### AD-25 — Operasi, rilis, dan data di perangkat

- **Binds:** R1, C1, C7, C14, epic-chat-dan-provider, epic-agent-shell, epic-rilis-publik
- **Prevents:** APK ditolak HP saat verifikasi developer berlaku untuk unduhan langsung (rollout global 2027); update gagal karena kunci berbeda atau `versionCode` turun; kunci hilang sehingga update tidak bisa ditandatangani, atau bocor sehingga update palsu bisa dibuat; dua epic paralel merilis APK yang saling tidak bisa menimpa; riwayat dan secret ikut backup awan; update rootfs menghapus workspace atau skill; build debug menimpa build release di HP uji.
- **Rule:**
  - **Distribusi:** v1 hanya berupa APK bertanda tangan yang diunduh manual dari GitHub Releases (C14). App tidak punya pemeriksa atau pemasang update; pengguna memperbarui dengan mengunduh APK baru. Setiap rilis memuat tepat satu aset `lumynoid-<versionName>.apk` plus `SHA256SUMS`.
  - **Rilis:** APK rilis hanya dibangun dari tag di `main` oleh satu workflow rilis. CI menolak tag yang `versionCode`-nya tidak lebih besar dari rilis sebelumnya, atau yang skema Room-nya tidak berada di garis migrasi `main` (AD-19).
  - **Verifikasi developer:** pemilik proyek mendaftarkan `dev.lusalhi.lumynoid` dan fingerprint SHA-256 kunci rilis lewat Play Console dengan akun penuh, setelah mengecek ketersediaan nama, sebelum APK bertanda tangan pertama keluar. Pre-release `v0.x` dan artefak CI yang ditandatangani terhitung APK pertama.
  - **Kunci:** kunci rilis dibuat sekali secara offline. Salinan terenkripsi beserta passwordnya disimpan di dua lokasi di luar GitHub milik pemilik proyek, dan fingerprint SHA-256 sertifikatnya di-commit di repo dan README. Di CI, kunci hanya ada di GitHub Environment `release` yang terproteksi (hanya tag di `main`, persetujuan manual); workflow `pull_request` dan `pull_request_target` tidak pernah mengaksesnya. Penandatanganan di luar workflow rilis memakai `workflow_dispatch` di environment yang sama. v1 tidak merotasi kunci; bila kunci bocor, rotasi lewat lineage APK Signature Scheme v3 dan kunci baru didaftarkan sebelum APK pertama yang memakainya.
  - **Build dan uji:** `dependenciesInfo { includeInApk = false }`. Build debug memakai `applicationIdSuffix ".debug"`, hanya dipasang lewat `adb`, dengan debug keystore bersama yang di-commit. Pengujian di HP sungguhan memakai APK rilis (pre-release GitHub dari tag `main`).
  - **Backup:** `allowBackup="false"`, ditambah `dataExtractionRules` yang mengecualikan Room, blob, `filesDir`, dan secret store dari cloud backup maupun transfer antarperangkat.
  - **Rootfs dan data:** rootfs disimpan di folder berversi yang terpisah dari `workspace/`, data skill, dan lingkungan paket bersama (AD-28). Setelah rootfs diganti, skill terpasang dan lingkungan paket tidak berubah.
  - **Persetujuan unduhan:** unduhan rootfs meminta persetujuan pengguna satu kali; paket Linux mengikuti kartu pemasangan (AD-28).
  - **Diagnostik:** crash ditangkap handler lokal tanpa jaringan, dengan secret dan isi prompt dibersihkan, lalu bisa diekspor pengguna lewat share sheet. Bila R8 aktif, `mapping.txt` tiap rilis dilampirkan ke rilis GitHub.

### AD-26 — Budget per tugas dan tool call rusak

- **Binds:** R12, C11, epic-agent-shell, epic-hemat-kuota
- **Prevents:** tugas berhenti diam-diam saat model gratis mengirim tool call kosong; satu tugas menghabiskan kuota harian; epic 2 dan 4 sama-sama atau tidak sama sekali menangani retry.
- **Rule:**
  - Runner menegakkan batas panggilan LLM per tugas: `MAX_LLM_CALLS`, default 20 dan bisa diatur pengguna. Tugas yang melewatinya berakhir `TaskFailed(BUDGET_EXHAUSTED)`.
  - Retry karena limit dan kuota menjadi milik router (AD-12).
  - Untuk `MalformedToolCall`, runner mengirim satu pesan perbaikan lalu mencoba lagi sekali. Jika masih rusak, tugas berakhir `TaskFailed(MALFORMED_TOOL_CALL)` yang terlihat pengguna. Event `LlmRetry` dan `ToolCallRejected` dicatat.

### AD-27 — Project memiliki workspace, percakapan memiliki riwayat

- **Binds:** R13, R16, epic-projects, epic-tugas-terjadwal, epic-hemat-kuota, epic-rilis-publik, epic-shell-bebas. Berlaku mulai rilis Projects; Story 2.12 tetap memakai kontrak Epic 2.
- **Prevents:** chat kedua membuat workspace baru untuk proyek yang sama, mengirim riwayat chat lain ke provider, atau menghapus file bersama saat satu chat dihapus; jadwal atau kartu lama memakai workspace yang sudah dihapus.
- **Rule:**
  - Project memiliki ID workspace unik dan stabil; semua anggotanya berbagi file di workspace itu. Paket Linux bukan milik proyek (AD-28). `ProjectPort` mengelola metadata, instruksi pengguna, dan penghapusan. `ConversationPort` menetapkan keanggotaan nol atau satu Project saat membuat chat atau mengadopsi data lama. Tidak ada pindah chat antarproyek. Metadata dan keanggotaan persisten di `:data`; operasi file tetap milik `:userland`.
  - Saat menerima tugas, `TaskRunner` memperoleh scope workspace dari keanggotaan tersimpan. Resume approval hanya melanjutkan scope yang sama dan masih aktif. Chat biasa memakai workspace sementara miliknya (keputusan 2026-12-09): dibuat saat pertama dibutuhkan di root yang terpisah dari `workspaces/<conversationId>` Epic 2 (agar tidak memicu adopsi Project), dan tidak terlihat lewat tool app dari chat atau proyek lain. Scope proyek yang hilang, invalid, atau sedang dihapus tidak jatuh ke workspace sementara; tolak akses, jangan fallback ke ID percakapan.
  - Scope workspace bertipe `WorkspaceScope = Project(workspaceId) | ChatScratch(conversationId)`, ditentukan runner saat penerimaan tugas, dibawa di `ToolContext`, disimpan di rekaman tugas dan event artefak, dan dipakai preview (AD-18). `:userland` memetakan tiap jenis ke root-nya sendiri; ID string saja tidak pernah menjadi alamat workspace.
  - Hapus chat biasa berjalan di dalam gerbang serial di bawah: catat penghapusan, `:userland` menghentikan proses latar chat itu (AD-29) lalu menghapus workspace sementara lewat port di `:core`, baru data chat dihapus. Hapus chat proyek juga menghentikan proses latar chat itu, tanpa menghapus workspace proyek. Langkah ini dapat diulang; saat start, workspace sementara tanpa percakapan hidup disapu.
  - Sebelum request pertama, runner mengambil satu snapshot instruksi proyek yang disunting pengguna, berlaku untuk semua request dan resume approval dalam tugas itu. Instruksi dibatasi saat disimpan; tidak menambah izin tool. Hanya riwayat dan hasil tool dari percakapan tugas masuk konteks. Isi file masuk setelah dibaca lewat tool, bukan otomatis. Epic Hemat Kuota memperlakukan snapshot instruksi sebagai `Pinned` (AD-13).
  - Penerimaan tugas, mutasi keanggotaan, dan penghapusan memakai satu gerbang serial: cek target aktif dan catat penerimaan tugas sebelum melepas gerbang, atau cek scope idle dan mulai penghapusan sebelum melepasnya. Jika penerimaan menang, penghapusan ditolak selama tugas sedang diterima, antre, berjalan, atau menunggu persetujuan; jika penghapusan menang, tolak penerimaan baru. Ini berlaku juga untuk hapus satu chat, yang hanya membersihkan data chat.
  - Setelah konfirmasi UI, `ProjectPort.delete` mencatat `DELETING` di dalam gerbang sebelum cleanup dan tidak menerima kerja, anggota, atau preview baru untuk proyek itu. Cleanup memakai pemilik di AD-5: `ConversationPort` untuk chat, event dan blob; `:userland` untuk proses latar (dihentikan lebih dulu, AD-29) lalu workspace; lingkungan paket bersama tidak ikut dihapus (AD-28). Simpan identitas proyek dan workspace sampai pemilik menyelesaikan cleanup; baru hapus metadata proyek. Cleanup dapat diulang setelah interupsi. Rootfs dan provider tidak ikut dihapus.
  - Epic Projects tidak memerlukan `SchedulerPort`. Epic Tugas Terjadwal menambahkan pembatalan jadwal ke alur penghapusan dan pemeriksaan target lewat AD-16. Jangan menyelesaikan penghapusan proyek jika penonaktifan jadwal terkait gagal.
  - Upgrade dari APK Story 2.12 mempertahankan ID chat dan event, data tugas historis, serta blob per chat. Untuk setiap chat lama, periksa kedua root privat Epic 2 (`workspaces/<conversationId>` dan `coding-installs/<conversationId>`) tanpa membuat direktori. Jika ada data di salah satu root, buat tepat satu Project memakai `<conversationId>` sebagai ID workspace lama; file dan paket tidak dipindah atau disalin. Direktori kosong saja tidak membuat Project; kegagalan baca bukan bukti bahwa data tidak ada. Migrasi skema mengikuti AD-19. Adopsi filesystem berjalan di luar transaksi migrasi skema, persisten dan aman diulang, serta selesai sebelum task atau preview dipakai. Preview lama tetap memakai percakapan dan event asal (AD-18). APK Epic 2 belum memiliki jadwal untuk dimigrasikan. Sejak keputusan 2026-12-08, `coding-installs` tidak lagi dibaca untuk adopsi dan dihapus saat pembaruan; hanya `workspaces/<conversationId>` yang menentukan Project.

### AD-28 — Satu lingkungan paket Linux untuk semua proyek

- **Binds:** R4, R7, R13, R14, R16, C8, epic-paket-linux, epic-projects, epic-skill-pihak-ketiga, epic-shell-bebas. Keputusan pemilik 2026-12-08 dan 2026-12-09; menggantikan akar paket per proyek.
- **Prevents:** paket yang sama diunduh ulang di tiap proyek; pip atau npm global menimpa file milik paket Debian; dua jalur pemasangan menulis akar paket yang berbeda; hapus proyek menghapus paket yang dipakai proyek lain; rencana dipasang di atas lingkungan yang sudah berubah; app membawa runtime yang tidak bisa dipakai agent.
- **Rule:**
  - App punya tepat satu lingkungan paket glibc, milik `:userland`, terpisah dari rootfs dasar, workspace, dan data skill. Lingkungan dibuat dari salinan rootfs dasar saat pemasangan pertama dan mencatat versi rootfs asalnya; mengganti rootfs dasar tidak mengubahnya.
  - Semua tool paket (rencana, pasang, hapus) dan tool shell (AD-20, AD-29) memakai lingkungan itu dari chat mana pun, proyek maupun chat biasa; `/workspace` adalah workspace tugas (AD-27).
  - Identitas paket adalah `(ekosistem ∈ {deb, pip, npm}, nama)`; rencana, daftar paket diminta, dan kartu hapus memakai identitas ini. Lokasi pip/npm (global di lingkungan ini, atau per proyek/chat di workspace) adalah argumen rencana: agent menanyakan atau mengikuti pilihan pengguna di chat, kartu menampilkan lokasi itu, dan pengguna yang ingin lokasi lain menolak lalu meminta ulang. Persetujuan tidak membawa payload pilihan.
  - pip dan npm global adalah mutasi lingkungan ini dengan aturan di bawah. pip memakai `--break-system-packages` tanpa menyentuh penanda `EXTERNALLY-MANAGED`, cache pip/npm tidak dipersist, dan mutasi pada salinan staging ditolak bila ada perubahan di luar `/usr/local`. Keadaan yang diikat rencana adalah digest gabungan status dpkg dan catatan paket global pip dan npm di `/usr/local`, dihitung dari isi lingkungan. Rencana pip/npm mengikat resolusi lengkap (nama, versi, hash artefak) dan dipasang dari resolusi itu tanpa resolve ulang. Kartu hapus paket deb mencantumkan paket pip/npm global yang kehilangan interpreternya.
  - pip dan npm per proyek atau chat memakai rencana dan kartu yang sama (paket, versi, resolusi, lokasi), tetapi bukan mutasi lingkungan dan tidak memegang kunci lingkungan; prefix-nya tetap buatan app `/workspace/.lumynoid/pip` dan `/workspace/.lumynoid/npm`. `Userland.exec` selalu menyetel `PATH`, `PYTHONPATH`, dan `NODE_PATH` ke prefix workspace lalu `/usr/local`, dan mengarahkan instalasi default pip/npm ke prefix workspace. Instalasi ke `/usr/local` di luar tool pasang tidak didukung.
  - Pasang dan hapus adalah satu-satunya mutasi yang dikelola app; perubahan dari perintah shell (AD-29) tidak dijamin atomik dan membuat rencana basi lewat digest. Keduanya berjalan di bawah satu kunci lingkungan yang juga dipegang `shell_exec` selama perintahnya berjalan. Proses latar tidak memegang kunci itu dan tetap berjalan saat mutasi menukar lingkungan, seperti `apt upgrade` di sistem yang hidup (keputusan pemilik 2026-12-10); file yang dibuka setelah pertukaran berasal dari lingkungan baru. Rencana mengikat paket, versi, sumber, dan keadaan lingkungan saat dibuat; mutasi menolak rencana yang keadaan lingkungannya sudah berubah. Mutasi diterbitkan atomik: gagal, Stop, atau crash menyisakan lingkungan lama.
  - Hapus paket berkelas `DESTRUCTIVE` (AD-7); kartunya menampilkan semua paket yang ikut terhapus. Paket esensial rootfs dasar tidak bisa dihapus.
  - Penghapusan proyek tidak menyentuh lingkungan paket. Akar paket per proyek dari versi sebelumnya dihapus saat pembaruan tanpa dipindah.
  - App tidak membawa paket, runtime bahasa, atau skrip bawaan untuk tugas coding atau skill. Skrip skill memakai lingkungan ini (AD-21).

### AD-29 — Shell bebas dan proses latar

- **Binds:** R4, R8, R11, R16, C2, C5, C6, C8, epic-shell-bebas, epic-projects, epic-skill-pihak-ketiga. Keputusan pemilik 2026-12-10.
- **Prevents:** dev server hidup tanpa terlihat pengguna atau setelah chat atau proyeknya dihapus; rilis sesi tugas mematikan proses latar atau mencabut `/skills` darinya; proses latar menahan slot tugas atau kunci lingkungan; izin shell bocor ke chat lain, tool lain, atau tugas terjadwal; dua story menyimpan izin, registri, log, atau pratinjau dalam bentuk berbeda; pratinjau server membuka jaringan untuk pratinjau file.
- **Rule:**
  - **Tool.** `shell_exec(command, cwd?, timeoutSeconds?)` menjalankan perintah di depan (default 120 detik, maks 900); outputnya dibatasi 32 KiB kepala dan 16 KiB ekor seperti `shell_package_run` (pengecualian AD-6). Proses latar memakai `shell_process_start(command, cwd?, port?)`, `shell_process_logs(processId, offset?)`, `shell_process_list()`, dan `shell_process_stop(processId)`. `cwd` relatif terhadap `/workspace`. `shell_package_run` tidak lagi didaftarkan; event lamanya tetap dirender (AD-10, AD-19), dan panduan skrip skill di konteks mengikuti ada tidaknya `shell_exec`. Deskripsi tool meminta server mendengarkan di `127.0.0.1`, tanpa penegakan.
  - **Eksekusi.** Perintah berjalan sebagai `bash --noprofile --norc -c <command>` dengan env yang disetel app (AD-28) dan tidak ditimpa profil. `HOME` di-bind ke `/workspace/.lumynoid/home` dan `/tmp` ke folder sesi di cache, keduanya di luar akar lingkungan paket. Bila lingkungan paket belum ada, tool shell membuatnya dulu dari rootfs dasar (AD-28); shell tidak pernah berjalan di rootfs dasar. Perintah shell boleh mengubah lingkungan (mis. `apt-get`) tanpa diblok (C8); perubahan itu tidak atomik dan membuat rencana paket yang ada menjadi basi lewat digest AD-28.
  - **Risiko.** `shell_exec` dan `shell_process_start` berkelas `DESTRUCTIVE`. `shell_process_logs` dan `shell_process_list` `READ_ONLY`; `shell_process_stop` `LOCAL_WRITE`. Ketiganya hanya melihat dan menyentuh proses milik percakapan tugas itu.
  - **Izin per percakapan.** Runner menandai `ApprovalRequested` untuk `shell_exec` dan `shell_process_start` dengan `conversationGrantOffered`; hanya kartu bertanda itu yang menampilkan "Allow all commands in this chat". Pilihan itu dikirim sebagai `ApprovalDecision.APPROVE_FOR_CONVERSATION`, yang ditolak runner bila tidak ditawarkan, dan dicatat sebagai `ApprovalResolved` disetujui dengan `conversationGrant = true`. Runner menyimpan izin di memori per `conversationId`. Sebelum `execute`, runner memeriksa izin; panggilan yang lolos karena izin tidak memancarkan `ApprovalRequested` dan `ToolResult`-nya membawa `viaConversationGrant = true`. Izin berlaku untuk kedua tool pada kelas apa pun kecuali `DENIED`, tidak untuk tool lain dan tidak untuk tugas `SCHEDULED`. Izin hilang saat proses app mati, percakapan dihapus, atau pengguna mencabutnya lewat `ApprovalPort.revokeConversationGrant(conversationId)` dari layar chat yang menampilkan izin aktif. Izin tidak pernah dipersist.
  - **Registri dan port.** `:userland` memiliki registri proses latar di memori dan mengimplementasikan `BackgroundProcessPort` di `:core`: `processes: Flow`, `stop(processId, reason)`, `stopAll(reason)`, `stopFor(conversationId, reason)`. Entri: `processId`, `conversationId`, `WorkspaceScope`, perintah, `cwd`, `port?`, waktu mulai, status `RUNNING | EXITED(code) | STOPPED(reason)` dengan reason `AGENT | USER | CHAT_DELETED | PROJECT_DELETED | KILLED_BY_SYSTEM` (kematian tanpa permintaan). UI membaca registri lewat port ini, bukan dari event log. Entri yang sudah berhenti beserta log-nya disimpan sampai percakapannya dihapus atau proses app mati.
  - **Batas.** Paling banyak 5 proses `RUNNING` untuk seluruh app; start berikutnya ditolak dengan pesan untuk model. Hanya `RUNNING` yang dihitung, menahan FGS, dan memegang wake lock. Batas 5 menghitung sesi, bukan proses OS; `[ASSUMPTION]` cukup di bawah batas 32 proses anak seluruh perangkat dan batas memori Android 17, diukur di HP pada story proses latar dan diturunkan bila perlu. `port` adalah deklarasi; start menolak `port` yang sudah dideklarasikan proses `RUNNING` lain.
  - **Log.** stdout dan stderr tiap proses masuk satu file log di cache, dibatasi 1 MiB dengan membuang bagian terlama, disapu saat app start. `offset` adalah jumlah byte sejak proses mulai; respons membawa `nextOffset` dan `droppedBefore`.
  - **Sesi.** Tiap proses latar adalah sesi PRoot sendiri di bawah supervisor, dikunci per `processId`, tidak pernah per `taskId`; rilis sesi tugas, `AWAITING_APPROVAL`, dan `TaskRunner.cancel` tidak menyentuhnya. Proses mendapat salinan kerja `/skills` sendiri (AD-21) yang dibuang saat proses berhenti. `shell_process_start` memegang kunci lingkungan AD-28 hanya selama me-resolve akar dan memulai proses; setelah itu tidak. Pembatalan tugas saat `shell_process_start` sebelum `ToolResult` tercatat menghentikan proses yang baru dimulai.
  - **Berhenti.** Berhenti mengirim SIGTERM ke grup proses, lalu SIGKILL setelah 5 detik. Pemicunya: `shell_process_stop`, Stop pengguna (layar chat atau notifikasi), hapus chat atau proyeknya, atau matinya proses app. Saat hapus, gerbang AD-27 hanya mencatat penghentian dan menolak start baru untuk percakapan itu; menunggu proses selesai berjalan di luar gerbang, sebelum workspace dihapus. Hapus chat dan hapus proyek memakai satu fungsi cleanup per percakapan yang memanggil `BackgroundProcessPort.stopFor` dan mencabut izin. Tidak ada batas waktu, restart otomatis, atau pemulihan saat app start.
  - **FGS.** Proses latar bukan tugas (AD-3). `AgentService` (FGS `specialUse`, tanpa timeout) tetap foreground dan memegang partial wake lock, diperbarui sebelum habis, selama ada proses `RUNNING` (pilihan pemilik 2026-12-10, menerima biaya baterai dan Play vitals). FGS punya satu notifikasi: channel `task_running` selama ada tugas `RUNNING` dengan baris jumlah proses, selain itu `background_process`. Stop semua adalah `PendingIntent` eksplisit `FLAG_IMMUTABLE` ke `AgentService` yang tidak diekspor. Saat start, app membaca `ApplicationExitInfo` dan memberi tahu pengguna bila app sebelumnya dimatikan karena memori.
  - **Lingkungan.** Proses latar tidak memegang kunci lingkungan saat berjalan; pasang dan hapus global berjalan sementara proses latar hidup (AD-28). `[ASSUMPTION]` PRoot tetap berjalan saat akar lingkungan ditukar; dibuktikan di HP pada story proses latar.
  - **Pratinjau server lokal.** Dibuka dari daftar proses, bukan dari `PreviewCard` (AD-10), dan hanya untuk proses `RUNNING` milik percakapan itu yang punya `port`; proses utama memeriksa kepemilikan dan status sebelum membuka. WebView berjalan di proses `:serverpreview` tersendiri yang memegang `INTERNET` dengan `setDataDirectorySuffix`; activity-nya tidak diekspor dan hanya menerima `processId`. Halaman `http://localhost:<port>/` dimuat dengan JavaScript menyala dan sub-resource internet diizinkan (pilihan pemilik). Cleartext hanya untuk `localhost` dan `127.0.0.1` lewat `domain-config` eksplisit (wajib API 29–36). Akses file dan content mati, tanpa JS bridge, dan navigasi top-level keluar loopback diblok di `shouldOverrideUrlLoading` dan di `shouldInterceptRequest` untuk request main-frame. Loopback di luar local network protection, jadi pratinjau tidak memakai `ACCESS_LOCAL_NETWORK`. Pratinjau ditutup lewat broadcast eksplisit tidak diekspor berisi `processId` saat prosesnya berhenti. Sapuan saat app start hanya berjalan di proses utama.

## Consistency Conventions

| Concern | Convention |
| --- | --- |
| Package / application id | `dev.lusalhi.lumynoid`; package per modul `dev.lusalhi.lumynoid.<modul>` (`:app` = `dev.lusalhi.lumynoid.app`); debug `dev.lusalhi.lumynoid.debug` |
| Identitas manifest | Literal `dev.lusalhi.lumynoid` hanya di `applicationId` (`:app/build.gradle.kts`). Manifest memakai `${applicationId}`, kode memakai `context.packageName`. Satu `FileProvider` di `:app` dengan authority `${applicationId}.files` dan path hanya `cache/export/`. Alias Keystore tetap `lumynoid_secret_v1`, tidak diturunkan dari nama package |
| ID | UUIDv7 sebagai `String` untuk semua entitas |
| Waktu | Disimpan sebagai epoch millis UTC; jadwal memakai waktu lokal + `zoneId` (AD-16) |
| Serialisasi | kotlinx.serialization; sealed hierarchy dengan `classDiscriminator = "type"`; setiap subtipe yang dipersist wajib punya `@SerialName` snake_case eksplisit yang tidak pernah diubah, dicek CI |
| Error lintas port | Sealed result/error bertipe; exception tidak menyeberangi port kecuali `CancellationException` |
| Konkurensi | Port berbentuk `suspend`/`Flow`; dispatcher diinjeksi; pembatalan tugas = pembatalan coroutine + matikan sesi userland tugas; proses latar tidak (AD-29) |
| Logging | Tanpa secret dan tanpa isi prompt di logcat release; jejak yang dilihat pengguna hanya event log, plus log proses latar dan registrinya (AD-29) |
| String UI | Bahasa Inggris di v1; semua di `strings.xml`, tanpa string hardcoded |
| Format angka dan waktu | `:core` dan adapter hanya mengirim nilai bertipe (`BigDecimal`, epoch millis + `zoneId`) di args `UiText`; pemformatan hanya di `:app` lewat satu `Formatters`. Jumlah di kartu `FINANCIAL` tampil verbatim tanpa pemisah ribuan, dengan titik desimal dan satuan (mis. `1000.5 USDT`). Waktu mengikuti format 24 jam sistem (`DateFormat.is24HourFormat`) |
| Notifikasi | Channel: `task_running` (low), `task_result`, `approval_needed` (high), `background_process` (low); notifikasi FGS tunggal memakai `background_process` hanya saat tidak ada tugas `RUNNING` (AD-29); dibuat di `:app` |
| Pengujian | `:core` diuji di JVM dengan `LlmPort` palsu yang diskrip; adapter dengan uji kontrak terhadap port; migrasi Room dengan `MigrationTestHelper` |
| Versi | `versionCode`/`versionName` di source, `versionCode` naik ketat per rilis (AD-25); `versionName` `v0.<urutan rilis>.<patch>`, nomor epic dicatat di release notes; v1 = `v1.0.0` |

## Stack

| Name | Version |
| --- | --- |
| Kotlin | 2.4.21 |
| Gradle | 9.6.0 |
| Android Gradle Plugin | 9.5.1 |
| KSP | 2.3.14 |
| Compose BOM | 2026.09.00 |
| compileSdk / targetSdk | 37 |
| minSdk | 29 `[ASSUMPTION]` |
| ABI rilis | arm64-v8a |
| kotlinx.coroutines | 1.11.0 |
| kotlinx.serialization | 1.13.0 |
| Ktor client | 3.6.1 |
| Room | androidx.room3 3.0.3 |
| jsoup | 1.24.1 |
| Readability4J | 1.0.8 (di balik port ekstraksi, dengan uji kontrak) |
| multiplatform-markdown-renderer (mikepenz) | 0.46.0 |
| proot + loader | dibangun dari source dengan NDK, 16 KB page-aligned; commit ditetapkan spike epic-agent-shell |

## Structural Seed

### Runtime: satu tugas dari pemicu sampai kartu

```mermaid
sequenceDiagram
  participant UI as Compose UI / Alarm receiver
  participant S as AgentService (FGS)
  participant R as TaskRunner (:core)
  participant C as ContextAssembler
  participant L as LlmRouter (:llm)
  participant T as Tool (snapshot registry)
  participant DB as Scope dan event log (:data)
  UI->>S: submit(TaskRequest)
  S->>R: submit
  R->>DB: resolve scope dan catat penerimaan (AD-27)
  R->>R: run (FIFO, satu RUNNING)
  loop sampai tanpa tool_calls atau MAX_LLM_CALLS
    R->>C: susun LlmRequest dari event log
    R->>L: stream(request)
    L-->>R: Routed, delta, tool_calls / LlmError
    R->>DB: append AssistantMessage / ToolCallRequested
    R->>T: assess(args)
    alt DESTRUCTIVE / FINANCIAL / EGRESS / PERSISTENT / tak terdefinisi
      R->>DB: append ApprovalRequested (AWAITING_APPROVAL, slot dilepas)
      UI->>R: ApprovalPort.resolve
      R->>DB: append ApprovalResolved (QUEUED di depan)
    end
    R->>T: execute(args)
    T-->>R: ToolOutcome
    R->>DB: append ToolResult
  end
  R->>DB: append TaskFinished / TaskFailed
  DB-->>UI: proyeksi: transkrip, kartu, log aksi, notifikasi
```

### Entitas inti

Relasi berikut menggambarkan target setelah fitur Projects diterapkan (AD-27); sebelum itu chat Epic 2 memakai satu workspace dengan ID percakapannya.

```mermaid
erDiagram
  CONVERSATION ||--o{ TASK : berisi
  PROJECT |o--o{ CONVERSATION : menaungi
  PROJECT ||--|| WORKSPACE : memiliki
  CONVERSATION |o--o| WORKSPACE : "chat biasa: sementara"
  TASK ||--o{ TASK_EVENT : menghasilkan
  TASK_EVENT ||--o| EVENT_BLOB : merujuk
  SCHEDULED_TASK ||--|| CONVERSATION : "punya satu"
  SCHEDULED_TASK ||--o{ TASK : memicu
  PROVIDER_CONFIG ||--o{ MODEL_PROFILE : menawarkan
  PROVIDER_CONFIG ||--|| SECRET_REF : memakai
  INSTALLED_SKILL ||--|| SKILL_FOLDER : "revisi (digest manifest)"
```

`TaskEvent` (sealed, minimum): `UserMessage(origin)`, `AssistantMessage`, `ToolCallRequested`, `ApprovalRequested`, `ApprovalResolved`, `ToolResult`, `ToolCallRejected`, `LlmRetry`, `ProviderSwitched`, `TaskQueued`, `TaskFinished`, `TaskFailed(reason)`, `TaskCancelled`, `Unknown`. Epic boleh menambah subtipe, tetapi tidak boleh mengubah arti subtipe yang sudah ada.

### Deployment, lingkungan, dan topologi eksternal

```mermaid
graph LR
  subgraph Build
    GH[GitHub repo publik] --> CI[GitHub Actions: build proot dari source, test, sign]
    CI --> REL[GitHub Releases: APK v0.N.x / v1.0.0]
  end
  subgraph HP pengguna
    APP[Lumynoid app] --> PR[PRoot: lingkungan paket, workspace, /skills]
  end
  REL -->|unduh manual| APP
  APP -->|HTTPS, key pengguna| LLM[Provider LLM: OpenAI-compatible, Anthropic, OpenRouter]
  APP -->|cari| SRCH[SearchPort: DuckDuckGo HTML, lalu SearXNG / Brave bila dikonfigurasi]
  APP -->|baca halaman| WEB[Situs web]
  APP -->|sekali, checksum| ROOTFS[Mirror rootfs upstream]
  APP -->|folder skill pada commit yang disetujui| GHS[GitHub]
  APP -->|arsip skill yang disetujui| NPM[npm registry]
  APP -->|query nama skill yang disetujui| SKS[skills.sh]
  APP -->|paket yang disetujui, checksum| DEB[Repositori Debian stable arm64]
  APP -->|pip/npm global yang disetujui| PKG[PyPI / npm registry]
  PR -->|perintah setelah kartu atau izin per chat, tanpa isolasi| EXT[Internet publik]
  APP -->|pratinjau server lokal 127.0.0.1:port| PR
```

- Tidak ada server Lumynoid. Lingkungan: `debug` (`.debug`, boleh emulator x86_64 tanpa shell) dan `release` (arm64-v8a, ditandatangani).
- Kunci tanda tangan rilis di CI hanya ada di GitHub Environment `release`, dengan dua cadangan offline di luar GitHub; fingerprint-nya diumumkan di README (AD-25).
- Halaman dibaca secara lokal (Ktor + jsoup/Readability4J), tanpa reader pihak ketiga. Jika semua backend pencarian gagal, tool mengembalikan error bertipe dan UI menawarkan konfigurasi backend.

### Source tree minimal

```text
lumynoid/
  core/        # TaskRunner, loop, ToolRegistry, gerbang, ContextAssembler, TaskEvent, semua port
  llm/         # adapter OpenAI-compatible & Anthropic, LlmRouter, RouterState, ProviderAdmin
  userland/    # launcher proot, workspace, mount /skills, rootfs installer, lingkungan paket, registri proses latar, tool shell_*
  web/         # SearchPort + backend, fetch + ekstraksi, tool web_*
  skills/      # (kini di :core + :data + :app) installer folder skill, resolver sumber, tool skill_install/skill_read
  scheduler/   # ScheduledTask, alarm, receiver re-arm, tool schedule_*
  data/        # Room (satu DB), blob store, secret store (Keystore), schemas/
  app/         # Compose UI, kartu, AgentService, notifikasi, composition root
  native/proot/  # source proot + loader yang di-pin, dibangun NDK ke jniLibs/arm64-v8a
```

## Capability → Architecture Map

| Capability / Area | Lives in | Governed by |
| --- | --- | --- |
| R1 tanpa langkah teknis | `:app` onboarding, `:llm` | AD-2, AD-15, AD-24, AD-25 |
| R2 provider + tes koneksi | `:llm` | AD-11, AD-12, AD-15, AD-23 |
| R3 chat streaming, daftar percakapan | `:app`, `:core`, `:data` | AD-2, AD-4, AD-19, AD-23 |
| R4 shell + coding | `:userland`, `:core` | AD-3, AD-6, AD-7, AD-14, AD-20, AD-28, AD-29 |
| R5 cari + baca web, sumber bisa dibuka | `:web` | AD-6, AD-8, AD-9, AD-13 |
| R6 tugas terjadwal | `:scheduler`, `:app` AgentService | AD-2, AD-7, AD-16, AD-22 |
| R7 skill folder Agent Skills | `:core`, `:data`, `:app`, `:userland` | AD-8, AD-13, AD-20, AD-21, AD-28 |
| R8 kartu konfirmasi | `:core` gerbang, `:app` kartu | AD-7, AD-10, AD-22, AD-29 |
| R9 log aksi | `:core`, `:data`, `:app` | AD-4, AD-13, AD-19 |
| R10 tahan prompt injection | `:core`, `:userland`, `:web` | AD-7, AD-8, AD-9, AD-21 |
| R11 preview hasil | `:app` | AD-10, AD-18, AD-29 |
| R12 hemat kuota | `:llm` router, `:core` ContextAssembler | AD-11, AD-12, AD-13, AD-23, AD-26 |
| R13 Projects | `:app`, `:core`, `:data`, `:userland` | AD-4, AD-5, AD-13, AD-16, AD-18, AD-19, AD-23, AD-27 |
| R14 paket Linux bersama, pip/npm, chat biasa | `:userland`, `:core` | AD-7, AD-14, AD-20, AD-25, AD-27, AD-28 |
| R16 shell bebas, proses latar, pratinjau server lokal | `:userland`, `:core`, `:app` AgentService dan pratinjau | AD-2, AD-3, AD-7, AD-14, AD-18, AD-20, AD-22, AD-27, AD-28, AD-29 |

## Deferred

| Item | Diputuskan oleh / saat |
| --- | --- |
| Distro rootfs (Alpine musl vs Debian glibc), commit proot, alternatif proroot; bukti W^X di perangkat API 37 | Spike pembuka epic-agent-shell, dalam batas AD-14 dan AD-25 |
| Format respons API pencarian skills.sh (`GET /api/search?q=`, tidak terdokumentasi resmi) dan penanganan perubahannya | Story 6.14, dalam batas AD-9 dan AD-21; fallback pencarian web |
| Besaran batas ukuran dan jumlah file folder skill, dan budget instruksi per skill | Story 6.13, dalam batas AD-13 dan AD-21 |
| Root dan nama folder workspace sementara chat biasa | Story 6.17, dalam batas AD-27 |
| Tata letak daftar proses latar dan izin aktif di layar chat; deteksi port dari log hanya sebagai tampilan, tidak membuka pratinjau tanpa konfirmasi | Story epic-shell-bebas, dalam batas AD-29 |
| Bukti di HP: batas 5 proses terhadap 32 proses anak perangkat dan batas memori Android 17; PRoot tetap hidup saat akar lingkungan ditukar | Story proses latar epic-shell-bebas, dalam batas AD-29 |
| Kebijakan rotasi, cooldown, dan sumber angka kuota per provider | epic-hemat-kuota, dalam batas AD-12 dan AD-23 |
| Preset provider dan model gratis yang andal untuk tool calling | epic-chat-dan-provider / epic-hemat-kuota; butuh uji sendiri |
| Backend pencarian default final (DuckDuckGo HTML rapuh: bot challenge) | epic-browsing-web; SearchPort membuat penggantiannya murah |
| Onboarding pengecualian baterai, panduan autostart per merek, izin notifikasi dan exact alarm, fallback bila izin ditolak | epic-tugas-terjadwal, dalam batas AD-16 dan AD-24 |
| Nama default proyek hasil upgrade, tata letak Projects, dan besaran batas instruksi | Epic Projects saat menyusun stories; bukan perubahan cakupan R13 atau AD-27 |
| Retensi dan ekspor riwayat chat | Sebelum epic-rilis-publik; backup awan sudah dimatikan (AD-25) |
| Lisensi Lumynoid (harus kompatibel dengan proot GPL-2.0 yang dibundel) | Story hitl pertama epic-chat-dan-provider |
| PSE Komdigi | epic-rilis-publik |
| Build reproducible dari tag | Sebelum F-Droid dipertimbangkan (v1.x); tanpanya F-Droid menandatangani dengan kunci kedua dan update lintas kanal gagal |
| GenUI/A2UI, Telegram, Sign in with ChatGPT | v1.x; titik sambungnya `TaskRunner.submit` (origin baru) dan `LlmPort` (adapter baru) |
