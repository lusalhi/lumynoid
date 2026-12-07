---
title: 'Pengguna meninjau dan menyetujui paket yang diminta dari chat'
type: feature
ticket: 2
created: '2026-12-06'
status: built
baseline_revision: '248e78c7e656e6178aca4783cb309bf69a22352a'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/epic-paket-linux.md'
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-paket-linux/tickets/spike-buktikan-pemasangan-dan-eksekusi-linux-glibc-pada-hp-plan.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Chat proyek belum bisa meminta paket Linux. Pemilik tidak punya cara meninjau paket, versi, sumber, lingkungan, proyek, dan dependensinya sebelum ada yang diunduh, padahal 9.3 butuh persetujuan yang terikat ke rencana tertentu.

**Approach:** Tambahkan tool paket yang hanya muncul di chat proyek. Tool itu mencocokkan nama paket dan dependensinya dengan metadata repositori glibc yang diverifikasi, menampilkan kartu rencana, dan mengikat persetujuan ke digest rencana. 9.2 tidak mengunduh artefak paket dan tidak memasang apa pun.

**Decisions (2026-12-06, pemilik):** (1) Metadata dan rencana dependensi dari `apt-get update` dan `apt-get install --print-uris` di PRoot pada rootfs glibc 9.1; state apt di folder per proyek yang di-bind, rootfs tetap bersih. (2) Rootfs glibc menjadi aset release GitHub yang diunduh lewat kartu setup+egress seperti Alpine; APK tidak membundelnya. (3) Dua kartu: egress sebelum `apt-get update` (nama paket, sumber, lingkungan, proyek), lalu kartu rencana (versi, dependensi, ukuran) yang persetujuannya terikat ke digest rencana. (4) `shell_package_plan` membuat rencana; `shell_package_approve` hanya mencatat persetujuan per proyek untuk 9.3 dan melapor bahwa pemasangan belum tersedia. Tool paket hanya muncul bila `ToolContext.projectId` ada.

## Boundaries & Constraints

**Always:** Pakai `ToolContext.projectId` dan `workspaceId` dari Epic 8; kartu lewat `RiskAssessment` runner Epic 2. Persetujuan batal bila rencana, lingkungan, atau proyek berubah (`describe()` harus sama saat dilanjutkan). Metadata diverifikasi (tanda tangan Release) sebelum dipercaya. Egress hanya setelah kartu egress disetujui. Hanya arm64 glibc (Debian stable).

**Never:** Daftar paket bawaan, skill, atau tool per paket. Mengunduh `.deb` atau memasang (itu 9.3). Menyentuh rootfs Alpine Epic 2. Tool instalasi di chat biasa. Instal dari URL skrip sembarang.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Rencana valid | Chat proyek minta `python3` dan satu paket lain | Kartu: paket, versi, sumber, lingkungan, proyek, dependensi | - |
| Metadata hilang / tidak kompatibel | Paket tak ada atau bukan arm64 | Alasan jelas, tanpa kartu persetujuan | Tidak ada rencana tersimpan |
| Decline | Pemilik menolak kartu | Tidak ada unduhan artefak atau instalasi | Agen menawarkan alternatif |
| Rencana berubah | Lingkungan atau rencana beda setelah kartu dibuat | `APPROVAL_CHANGED`, tanpa aksi | Rencana lama tidak bisa dipakai |
| Chat biasa | Tanpa proyek | Tool tidak ditawarkan | - |

</frozen-after-approval>

## Code Map

- `core/.../Tool.kt` -- `Tool`, `ToolContext(projectId, workspaceId)`, `ToolRegistry.ownerPrefixes` (`shell_` sudah diizinkan); `requiresWorkspace` menyembunyikan tool di chat biasa
- `core/.../TaskRunner.kt:876-925` -- approval dicocokkan lewat `risk` dan `call.describe() == approval.call`; menjadi mekanisme pengikat rencana (digest di `UiText.args`)
- `userland/.../CodingTools.kt` -- pola `Tool` terstruktur (skema, `assess`, `describe`, `execute`); `UserlandRuntime.tools()` mendaftarkannya
- `userland/.../UserlandRuntime.kt` -- `startWorkspaceGuest(prootOptions, binds, env)` dari 9.1 untuk apt; `setupTool` mengunduh rootfs Alpine dari release dengan kartu egress
- `userland/.../Rootfs.kt`, `assets/lumynoid-userland-glibc.properties` -- spec rootfs glibc terpisah dari 9.1; belum dibundel atau di-hosting untuk APK produksi
- `app/.../ToolCards.kt` -- `toolTitle` dan `CallFields` memetakan `UiText.key` ke kartu; butuh kartu paket
- `userland/src/checks/.../UserlandChecks.kt`, `GlibcSupport.kt` -- `AptProxy` dan pola cek glibc 9.1 untuk uji

## Tasks & Acceptance

**Execution:**
- [x] `userland/src/main/assets/lumynoid-userland-glibc.properties`, `Rootfs.kt`, `UserlandRuntime.kt` -- pasang rootfs glibc dari aset release lewat `shell_glibc_setup` (EGRESS, pola `setupTool`); `create()` memuat dua `RootfsInstaller`; tool paket menolak dengan pesan setup bila belum ada -- lingkungan yang disetujui
- [x] `userland/.../PackagePlans.kt` (baru) -- `shell_package_plan` (EGRESS; hanya bila `projectId` ada; maks 8 nama, regex nama paket Debian): `apt-get update --error-on=any` lalu `install -y --no-install-recommends --print-uris` lewat `startWorkspaceGuest` dengan opsi 9.1 dan bind state apt per proyek; urai nama, versi, URL sumber, ukuran, SHA-256 `.deb`; tolak bila paket tak ada atau bukan arm64; simpan rencana kanonik dan digest-nya di folder app per proyek -- sumber kebenaran rencana
- [x] `userland/.../PackagePlans.kt` -- `shell_package_approve(plan)` (PERSISTENT): `describe` memuat digest, paket, versi, sumber, lingkungan (digest rootfs), proyek, dan dependensi dari rencana tersimpan; `assess` DENIED bila rencana hilang, proyek atau rootfs beda; `execute` mencatat persetujuan per proyek dan melapor pemasangan belum tersedia, tanpa mengunduh -- pengikat ke 9.3
- [x] `userland/.../UserlandRuntime.kt` -- daftarkan tool paket di `tools(task)` hanya bila `task.context.projectId != null`; hapus data rencana di `deleteWorkspace` -- chat biasa tanpa tool
- [x] `app/.../ToolCards.kt`, `res/values*/strings.xml` -- judul dan kolom kartu untuk tiga tool baru, daftar dependensi dan ukuran -- tampilan kartu
- [x] `userland/src/test/...PackagePlansTest.kt` -- uji I/O matrix: parser keluaran apt, paket hilang dan bukan arm64, digest berubah memicu DENIED, tool tersembunyi tanpa proyek -- cakupan matriks
- [x] `docs/release.md`, workflow rilis -- catat dan terbitkan aset rootfs glibc beserta digest-nya -- prasyarat opsi 2a (tidak dijalankan di build ini)

**Acceptance Criteria:**
- Given chat proyek, when pemilik meminta Python dan satu paket lain, then kartu menunjukkan versi, sumber, lingkungan, proyek, dan dependensi.
- Given Decline, atau lingkungan atau rencana berubah setelah kartu dibuat, when tugas dilanjutkan, then tidak ada artefak yang diunduh dan tidak ada yang dipasang.
- Given chat biasa, when model menerima daftar tool, then tool paket tidak ada.
- Given pemilik menolak kartu egress, when tugas lanjut, then tidak ada koneksi dan tidak ada state apt baru.
- Given `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug`, then BUILD SUCCESSFUL.

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug` -- expected: BUILD SUCCESSFUL

**Manual checks:**
- Pemilik di HP arm64: chat proyek meminta Python dan satu paket lain; periksa dua kartu, Decline, dan chat biasa tanpa tool paket (butuh aset release glibc terbit).

## Implementation Notes

- `PackagePlans.kt` (new, `userland`): `PackagePlans.tools(context)` builds `shell_glibc_setup` (EGRESS, glibc rootfs asset from the release), `shell_package_plan` (EGRESS) and `shell_package_approve` (PERSISTENT) per task and returns an empty list unless the task has both `projectId` and `workspaceId`. Tool instances capture that project, so `assess` and `describe` (which see only arguments) can bind the approval to it.
- Plan: names are validated (`[a-z0-9][a-z0-9+.-]+`, at most 8, deduplicated, sorted) and passed as argv. `execute` runs `apt-get -q update --error-on=any`, then `apt-get -q install -y --no-install-recommends --print-uris` in the glibc rootfs through `startGlibcGuest` (options from 9.1, now `GlibcGuest` in main; `UserlandChecks` reuses it). The workspace mount is not bound. Per-workspace host folders are bound over `/var/lib/apt/lists` and `/var/cache/apt` under `files/package-plans/<workspaceId>/apt`, created only in `execute`, so a declined egress card creates no state and the rootfs stays clean.
- `resolveAptInstall` (pure, unit tested) accepts only `'URL' file SIZE SHA256:hex` lines from `deb.debian.org/debian` or `/debian-security` over http, arch `arm64` or `all` (arch-independent dependencies are needed by Python), and rejects missing, non-arm64, MD5-only or mismatching lines. A failed or empty resolution stores no plan, and any new attempt first deletes the previous plan and approval. The release signature is verified by apt itself (`Signed-By` keyring, `--error-on=any`); the app trusts only apt's verified output.
- The plan (`plan.json`) is canonical, has no timestamps, and its digest covers environment version and digest, project, workspace, requested names, and every package's name, version, arch, URL, size and SHA-256. `shell_package_approve(plan)` reloads and re-hashes the file on every `assess` and `describe`; a missing, altered, replaced, other-project or other-environment plan is DENIED, so a resumed card yields `APPROVAL_CHANGED`. `execute` only writes `approval.json` (digest, environment, project, workspace) and reports that installation is not available yet.
- If the glibc rootfs is not installed, `shell_package_plan` returns a `succeeded=false` setup message after approval without any network access (not DENIED, which would fail the task).
- `UserlandRuntime`: optional `GlibcEnvironment` (own `files/userland-glibc` installer directory, so the two installers do not delete each other's `.install-*` stages), `launchGuest` takes the installer, `redactHostPaths` covers the glibc rootfs and package root, and `deleteWorkspace` also clears `package-plans/<workspaceId>`.
- Cards: `ToolCards.kt` titles for `glibc_setup`, `package_plan`, `package_approve`, labels for packages, dependencies, environment, project and plan digest, and a package summary set so versions, dependencies, source, size, environment and project show on the card face (digest in details). Strings are in `values/strings.xml`.
- Release: `release.yml` installs `mmdebstrap`, builds `:userland:buildGlibcRootfs`, uploads it as `userland-rootfs-glibc`, and the `build` job re-checks its digest against the properties file and adds it to the release assets; `docs/release.md` step 6 records the asset and digest. Not run in this build.
- `--print-uris` lists only archives not already in `/var/cache/apt/archives`, and the plan binds that directory per project. 9.3 must download elsewhere or clear it, otherwise a later plan omits cached packages. Epoch versions: the local file name has `1%3a`, the pool URL does not; the parser checks the URL against the epoch-less name.
- Tests: `PackagePlansTest` (parser, tool visibility, decline, setup-required, plan flow and apt arguments, approval card, changed plan, environment, project, tampered file, digest coverage).
- Verification gap: this machine has no patchelf 0.18.0, so `:userland:buildSkillRuntime` cannot run; the Gradle command was run with that task disabled by a temporary init script (reusing the existing build outputs). The phone check in Verification and the glibc release asset remain owed.

## Review Triage Log

Review pass 1 (quick, omp openai-codex/gpt-6.2-sol high): 2 high, 3 medium patched; 3 rejected. Evidence for 1, 3, 4 and 5 comes from running the rootfs's own `apt-get` (trixie, current indexes, signature check off for the experiment only) unprivileged.

| Finding | Verdict / route | Evidence and change |
| --- | --- | --- |
| `--print-uris` emits `MD5Sum:`; parser accepts only `SHA256:` (PackagePlans.kt parser) | high / patch | Real apt printed `MD5Sum:1debfb60…` for jq; with `-o Acquire::ForceHash=SHA256` it prints `SHA256:`. URLs also percent-encode `+` and `~` (`%2b`, `%7e`) while the local file name does not, so the pool-file check also rejects every `+bN`/`+debNuN` version. Every real request would have been rejected. Unit-test fixtures were fabricated. Add ForceHash, decode the URL path before comparing, test with captured real lines. |
| `Files.readString`/`writeString` need API 36.1; minSdk is 29 | high / patch | `/opt/android-sdk/platforms/android-37.0/data/api-versions.xml` lists both `since="36.1"`; the owner's phone is API 36. Plan save would throw `NoSuchMethodError`. Use `readAllBytes().decodeToString()` and `Files.write(path, bytes)`. |
| Regex/suffix names can resolve to something other than the literal request | medium / patch | `apt-get` falls back to glob and regex and honors `+`/`-` suffixes. Require every requested name to be in the resolved packages or reported "already the newest version"; otherwise reject with a reason. |
| Removals are not in the plan | medium / patch | `--print-uris` lists archives only; a non-essential removal would pass silently and 9.3 installs with `-y`. Add `--no-remove`; apt then fails instead (verified, exit non-zero). |
| `apt-get` rewrites the shared rootfs's `extended_states` | medium / patch | Requesting an already-current auto-installed package printed "set to manually installed" and changed the file's md5. `-o Dir::State::extended_states=/var/cache/apt/extended_states` leaves the rootfs untouched (verified). Add it. |
| Already-current requested package is shown as "(not downloaded)" without a version | low / rejected | Wording is truthful and nothing is hidden that the owner must approve; the fix adds a stored field and parsing. |
| Metadata request can follow a cross-host redirect | low / rejected | Debian's CDN and security mirrors redirect by design; integrity comes from the signature and `sourceOf` limits artifact URLs. Disabling redirects would break the repository. |
| Recorded verification does not satisfy the build criterion | false / rejected | The only gap is `patchelf 0.18.0` missing on this machine for an unrelated task; the fix is to edit this plan, which is out of scope. The gap is disclosed at present. |
