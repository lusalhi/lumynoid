---
title: 'Kandidat APK bertanda tangan lolos uji CLI glibc di HP'
type: chore
ticket: '7'
created: '2026-12-07'
status: done
baseline_revision: 'bb7123332052951dad1ae6b784419b77784a1ead'
route: oneshot
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick-omp-gpt-6.2-sol-high]
review_loop_iteration: 0
context:
  - '{project-root}/docs/release.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Epic 9 (9.2–9.6, 9.8) belum pernah berjalan di APK bertanda tangan atau diuji penuh di HP. Rilis Publik v1 menunggu bukti itu.

**Approach:** Naikkan versi ke `v0.5.0` (`versionCode` 8), rilis kandidat dari tag di `main` sesuai runbook, lalu pemilik menguji APK dari GitHub Releases di HP arm64 dan hasil per cek dicatat di sini. Push, merge, dan tag hanya setelah pemilik mengonfirmasi.

</frozen-after-approval>

## Implementation Notes

Oneshot: a two-line version bump; the rest is the release run and the owner's phone checks. Status stays `in-progress` until the phone results are recorded.

- `v0.4.1` (2026-11-23) is the last release: `versionCode` 7, Room schema 7. This candidate has schema 9 and is the first signed APK carrying Epics 3–6 as well as Epic 9.
- The release job that builds and publishes the Debian rootfs has never run (`docs/release.md` step 6). If it rejects the tag, delete the tag, fix, and cut again.

- Released 2026-12-07: PR #21 merged and tagged `v0.5.0` at `62eb9357263c30fe963aa8db261fc4d27237918e`; release run 47777607219 passed `verify`, `build` and `publish`; pre-release https://github.com/lusalhi/lumynoid/releases/tag/v0.5.0.
- Downloaded assets: all 8 `SHA256SUMS` entries OK; APK SHA-256 `d43b00ad043453d467d55c7e2965a12d0170952f51d54c266865af6e374f1536`; signer `193903aa562f76b088b0f0ae605c7b21635c47591d9edc9356a0b4ed2873dcb4` passes `check_release.py apk` (package, versionCode 8, arm64-v8a only); rootfs 31,598,273 bytes, SHA-256 matches the pin.

- 2026-12-07 — Pemilik melaporkan cek `v0.5.0` di HP sudah dilakukan dan aman. Hasil per cek, perangkat, dan versi Android tidak dicatat.

## Release steps (after the owner confirms)

```
git push -u origin release/v0.5.0
gh pr create --base main --head release/v0.5.0
# CI green, then merge with a merge commit
git fetch origin && git tag v0.5.0 <merge commit of this PR>   # not whatever main has moved to
python3 .github/scripts/check_release.py tag --tag v0.5.0 --main origin/main
git push origin v0.5.0
# the owner approves the `release` environment when the build job waits
```

Then check the downloaded assets: `SHA256SUMS`, the signer against `config/release-cert-sha256.txt`, and the rootfs asset.

## Review Triage Log

Review pass 1 (quick, omp openai-codex/gpt-6.2-sol high): 5 findings, 1 false, 4 patched.

| Finding | Verdict / route | Evidence and change |
| --- | --- | --- |
| Signed handset acceptance still pending | false / rejected | Expected before the release run; status stays `in-progress`. |
| Tagging `origin/main` can pick up a later merge | low / patch | The runbook says to tag the merge commit; the release steps now do. |
| Upgrade check passes while Alpine stays on disk | medium / patch | Built-ins succeeding does not show cleanup; step 1 now compares app data size before setup. |
| Decline and approve need two requests | low / patch | A declined task replies without tools; step 3 now asks again. |
| Checklist skips parts of the 9.4 matrix | medium / patch | Step 4 now covers dynamic binaries, workspace output and the wrong-ABI case; environment is recorded. |

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :data:testDebugUnitTest :app:testDebugUnitTest :userland:testDebugUnitTest` -- expected: BUILD SUCCESSFUL
- `python3 .github/scripts/check_release.py --self-test` -- expected: self-test passed

**Manual checks (HP arm64, pemilik).** Catat revisi, versi, digest, signer, perangkat, lingkungan, dan hasil per cek.

0. Sebelum memperbarui: di `v0.4.1` bertanda tangan, jalankan setup runtime (Alpine) dan satu operasi bawaan di sebuah proyek. Catat chat dan proyek yang ada, serta ukuran data app di Pengaturan Android.
1. Pasang `v0.5.0` di atasnya tanpa uninstall. Buka app: chat, proyek, dan provider tetap ada, tunggu sekitar 1 menit (penghapusan Alpine berjalan di background), lalu sebelum setup apa pun cek bahwa ukuran data app turun. Cocokkan SHA-256 APK dengan `SHA256SUMS`.
2. Operasi bawaan: satu kartu setup; `versions` = `v22.23.5` dan `10.9.9`; `shell_npm_install` dan formatter JSON berhasil.
3. Chat proyek baru: minta `python3`. Kartu menunjukkan paket, versi, sumber, lingkungan, proyek. Tolak: tidak ada unduhan. Minta lagi, lalu setujui: terpasang.
4. Pasang `nodejs`, `golang-go`, `git`, `ffmpeg`. Jalankan: skrip shell dengan stdin, pipa, dan proses anak; CLI Python dan Node; program Go yang dikompilasi di proyek; `git` dan `ffmpeg` (biner dinamis glibc). Output, kode keluar, dan berkas hasil di workspace benar, termasuk satu yang gagal. Biner Go `GOARCH=amd64` gagal dijalankan tanpa jatuh ke jalur lain.
5. Stop dan timeout pendek saat ada proses anak: proses berhenti, eksekusi berikutnya jalan.
6. Tutup dan buka app: chat lain di proyek yang sama memakai paket tanpa unduh ulang; proyek lain tidak mendapatkannya.
