---
review: rubric-walker + currency (skill replan update pass)
target: architecture-lumynoid.md, working-tree diff vs f6da4ec (AD-5, AD-14, AD-15, AD-18, AD-20, AD-21, AD-25, AD-27, AD-28, entity diagram, deployment diagram, source tree, capability map, Deferred)
drivers: initiative R7, R8, R14, C8 and the 2026-12-09 Decision lines; Epic 6 R1, R2, R4; stories 6.12-6.18 (epic tickets.toml ids 12-18)
reviewed: 2026-12-09
verdict: 'The direction is sound, and 6.12 can be built against it as written. Five gaps would let 6.13, 6.14, 6.15 and 6.18 diverge or contradict the code: (1) ungated pre-card egress from skill_install and a skills.sh destination that AD-9 does not cover; (2) pip/npm global "same rules" that the dpkg-only staleness fingerprint and apt-only verification cannot enforce; (3) a card-time location choice that the approval model cannot carry; (4) a module/port story that contradicts settings.gradle.kts; (5) an undefined revision digest, storage and legacy migration behind a writable mount. The marketplace rule "only skills/" is wrong for the main real marketplace.'
---

# Rubric + Currency Review: skill replan (2026-12-09)

## Verdict

**The decision to make skills plain folders, run through the one PRoot path, is coherent. The changed ADs remove the isolated runtime cleanly, and nothing they keep contradicts R7, R8 or C8. 6.12 (removal) can proceed. The spine does not yet fix several divergence points that 6.13, 6.14, 6.15 and 6.18 will each have to invent. Two of them also conflict with code that already exists.**

Method:
- Read the spine diff and the full AD-1 to AD-28 text.
- Read the initiative R7, R8, R14 and C8 text and its 2026-12-09 Decision lines, Epic 6 and its stories 6.12-6.18.
- Read `settings.gradle.kts`, the module `build.gradle.kts` dependencies, `SkillCatalog.kt`, `InstalledSkillStore.kt`, `TaskRunner.submitSkillInstall`, `ChatViewModel.installSkillPackage`, `PackagePlans.kt`, `PackageRun.kt` and `TaskEvent.ApprovalResolution`.
- Web: cloned `vercel-labs/skills` (v1.10.1, commit b8bd983, 2026-12-09) and read its search and hash code. Read the Claude Code plugin manifest reference and the marketplace pages. Fetched `anthropics/skills` `.claude-plugin/marketplace.json` and `skill-creator/scripts/package_skill.py`. Read the Debian npm `README.Debian` and the PyPA externally-managed-environments specification.

## Findings

### F1 — High — AD-21, AD-9: `skill_install` is an ungated egress channel, and skills.sh is an unlisted query destination

- **Problem:**
  - AD-21 says `skill_install` "hanya menghasilkan kartu". Story 6.14 says the app first *downloads and checks* the chosen revision, then shows the card. The download is therefore an HTTPS request to an agent-chosen URL with no card. An injected link (from a web page, a SKILL.md or tool output) can encode data in that URL. AD-9 closes exactly this hole for `web_read`, but its rule is scoped to `web_read`.
  - Story 6.14's verify line is stricter than the spine. It requires that text in search results or SKILL.md "tidak menghasilkan kartu tanpa permintaan pengguna". AD-21 only guarantees "no install without Approve", which is weaker.
  - AD-9 says query text goes "hanya ke backend pencarian yang dikonfigurasi", and Epic 5 C2 requires approval of the query *and its destination*. skills.sh is a new destination. The spine names no tool for the skills.sh query, gives it no risk class, and does not amend AD-9. "Query pencarian mengikuti aturan persetujuan Epic 5" does not say whether this is `web_search` with a new backend, a new `skill_search` tool, or part of `skill_install`.
- **Fix:** Add to AD-21, mirroring AD-9:
  - `skill_install` may fetch before its card only when its argument exactly matches a link or name the user typed in this task, or a candidate returned in this task by an approved resolver (skills.sh, marketplace). Anything else is `DENIED`, or `EGRESS` with the host shown.
  - Name the skills.sh query tool (e.g. `skill_search`) and make it `EGRESS`, with skills.sh as the card destination.
  - Amend AD-9's last bullet to allow that one extra destination.
  - Redirects are re-assessed per hop, as in AD-9.
- **Blocks:** 6.14 (and 6.15, which reuses its download path).

### F2 — High — AD-28: "Same rules" for pip/npm global cannot be built on the current mutation code

- **Problem:** AD-28 says pip/npm global installs are mutations of the shared environment "dengan aturan yang sama" and write only to `/usr/local` without overwriting dpkg files. The existing implementation (`PackagePlans.kt`) cannot carry that without spine-level choices:
  - **Staleness:** `currentPlan()` binds a plan to `environmentVersion`, `environmentSha256` and `sha256(var/lib/dpkg/status)`. pip and npm never touch dpkg status. A pip-global install therefore leaves pending apt plans "current", and vice versa. AD-28's "mutasi menolak rencana yang keadaan lingkungannya sudah berubah" is not enforced for the new mutation kind.
  - **Verification:** apt installs pin `name=version` and `verifyArchives()` checks them against the plan. The spine says nothing about how a pip/npm plan binds the *resolved transitive set*, or whether it binds hashes (`pip --require-hashes`, npm `integrity`). C8 lists "verifikasi artefak" as a control.
  - **Removal card:** "kartunya menampilkan semua paket yang ikut terhapus" only covers dpkg dependents. Removing `python3`, `python3-pip` or `nodejs` silently breaks every pip/npm global package under `/usr/local`, and the card would not list them.
  - **"Only /usr/local":** this is not literally true. pip and npm also write caches under `$HOME` (`/root/.cache/pip`, `/root/.npm`). The PEP 668 bypass is also unspecified. Deleting `/usr/lib/python3.*/EXTERNALLY-MANAGED` would itself modify a dpkg-owned file; `--break-system-packages` does not.
  - **Install-time code:** npm `postinstall` and pip sdist builds run package code during the mutation. AD-21 bans lifecycle scripts for skill installs; AD-28 is silent for pip/npm.
  - **Shadowing:** under PEP 668, `/usr/local/lib/python3.*/dist-packages` precedes the distro path on `sys.path`. A pip-global package can shadow, without overwriting, a Debian Python module. `npm i -g npm` likewise puts `/usr/local/bin/npm` ahead of `/usr/bin/npm`. "Tanpa menimpa" is satisfied but does not prevent breakage.
- **Fix:** In AD-28:
  - Define environment state as dpkg status plus a manifest of `/usr/local` (pip and npm global listings).
  - Bind pip/npm plans to the exact resolved set with hashes or integrity values.
  - Use `--break-system-packages` and no persistent cache per call. Never touch the EXTERNALLY-MANAGED marker.
  - Enforce "only `/usr/local`" by diffing the staging tree after the mutation and rejecting the commit on changes elsewhere or to dpkg-owned paths. The staging copy plus rename is already there.
  - Make removal of `python3`/`nodejs`-family packages list the affected pip/npm globals.
  - State whether install scripts run (C8 accepts it, but the card must say so).
- **Blocks:** 6.18.

### F3 — Medium — AD-28, AD-7, AD-22: The per-project/global choice "on the card" has no place in the approval model

- **Problem:**
  - Story 6.18 and R14 say the user *chooses* the location on the card, and that the card binds package, version and source.
  - The spine splits the paths: per-project pip/npm is "eksekusi biasa berkartu", i.e. `shell_package_run`, assessed `DESTRUCTIVE` and showing only argv. Global is a planned `PERSISTENT` mutation.
  - `ApprovalResolution` is `{APPROVED, DENIED, EXPIRED, CANCELLED}`, with no payload. AD-7 binds approval to the args assessed before the card. A choice made on the card would change both the args and the risk class after assessment.
  - Per-project installs on a plain exec card also do not bind a version or registry, unlike what R14 requires.
- **Fix:** Pick one and write it down:
  - (a) The agent picks the location. The card shows it, and Decline plus re-ask changes it. Per-project installs must carry pinned `name==version` and the registry in argv, which the tool checks.
  - (b) Extend `ApprovalResolved` with a typed choice from a closed set, declared by the tool and re-assessed before execute. This is a new AD-7/AD-22 rule.

  Then align the 6.18 text with the choice.

### F4 — Medium — AD-1, AD-5, AD-21, AD-23 (ratification): The module and port story contradicts the code

- **Problem:**
  - `settings.gradle.kts` includes `:core, :llm, :data, :userland, :scheduler, :app` only. There is no `:skills` (and no `:web`).
  - The changed AD-5 row and capability map correctly place skills in `:core` + `:data` + `:app`. The paradigm table, the AD-1 mermaid graph (`skills --> core`, `app --> skills`) and the source tree (`skills/  # (kini di ...)`) still show a `:skills` module. AD-1 says the graph *is* the dependency rule, so the spine contradicts itself and the code.
  - AD-21 mounts the skill folder at `/skills/<id>`, which is `:userland` work. The folder is stored by `:data` (`InstalledSkillStore`, `filesDir/installed-skills`). Code confirms `:userland` depends only on `:core`. No port is named for how `:userland` learns the host path of an approved revision.
  - `SkillInstallPort` (AD-21, AD-23) does not exist. Installs go through `TaskRunner.submitSkillInstall` from `ChatViewModel`, which opens a new chat and waits on the existing `skill_install` card. AD-21 does not say whether `SkillInstallPort` replaces `SkillCatalog.install` or wraps the runner path.
  - The network resolvers (GitHub, skills.sh, marketplace) cannot live in Kotlin-pure `:core` (AD-1), and no adapter is assigned. The source tree hints at `:app`.
- **Fix:**
  - Remove `:skills` from the paradigm table, the graph and the tree.
  - State that skill domain logic lives in `:core`, storage in `:data`, and resolvers and tools in `:app`.
  - Name a `:core` read port, e.g. `SkillCatalog.folders(): Map<id, HostPath>`, that the composition root hands to `:userland`.
  - Define `SkillInstallPort` as the existing `TaskRunner.submitSkillInstall` path, or rename it to match the code.
- **Blocks:** 6.13 (mount), 6.14 (resolver placement).

### F5 — Medium — AD-21: Revision digest, storage and legacy migration are undefined behind a writable mount

- **Problem:**
  - **Digest:** "Digest manifest isi folder" has no canonical form. The sources differ: GitHub trees carry mode 100755, `.skill` and zip archives may or may not keep the exec bit, npm tarballs have a `package/` prefix, and `.skill` has a top-level `<name>/` folder. If 6.13 and 6.14 hash differently, the same skill from two sources produces different revisions. That is the divergence AD-21's Prevents names. A de-facto convention exists: skills CLI `computedHash` (skills-lock v2). It sorts by UTF-8 path, frames entries as `path\0len\0content`, normalises CRLF to LF in text files, follows in-folder symlinks and excludes `.git` and `__pycache__`. So it is not byte identity.
  - **Writable mount:** "Folder revisi di-mount ... dengan akses tulis; pasang ulang revisi memulihkannya" leaves open what is restored from. Options are a pristine copy kept by `:data` or a re-download; an HTTPS archive may since have changed and would need a new card.
  - **Prevents vs Rule:** Prevents claims "persetujuan lama dipakai untuk isi yang berubah", but scripts edited in place run under the old install approval. The per-call exec card shows only `python3 /skills/x/run.py`, which looks identical. Under C8 a program can also rewrite the `:data` record that holds the SKILL.md copy and its hash. The "prompt injection rewriting instructions" Prevents therefore holds only for in-band writes through `/skills`.
  - **Story text:** 6.13's description and verify still say the folder is "baca-saja di PRoot", which contradicts the owner's write-access choice now in the spine.
  - **Legacy records:** pre-6.12 records (`document` or base64 npm `cli` JSON, approval bound to the SKILL.md or archive sha256) must become folder revisions. The spine does not say whether they are converted without a new card, or how their digest is computed. 6.12 ("tetap tercatat") and 6.13 ("tetap jalan sebagai folder") can diverge.
- **Fix:**
  - Specify the manifest: path normalisation, top-level-folder and `package/` stripping, whether the exec bit counts, CRLF handling, exclusions. Adopting `computedHash` v2 is the cheapest interoperable choice.
  - Keep a pristine copy owned by `:data`, and verify the digest (or re-materialise the working copy) at task start.
  - Scope the Prevents claim to in-band writes, and name the C8 residual.
  - Add a migration bullet: legacy records are converted once on upgrade, and their old approval is kept or a new card is required.
  - Update the 6.13 text.

### F6 — Medium — AD-21 (currency): "From a plugin marketplace only the `skills/` folder is installed" is wrong for real marketplaces

- **Problem:** The official plugin reference says:
  - plugin.json `skills` *adds* directories to the default `skills/` scan;
  - a plugin with a root `SKILL.md` and no `skills/` loads as one skill;
  - when an entry's `source` is the marketplace root and it lists `skills`, **only those** subdirectories load.

  `anthropics/skills` `.claude-plugin/marketplace.json` uses exactly that shape: several plugins, each with `"source": "./"`, `"strict": false` and their own `skills: [...]` list. Under the spine's rule, every plugin there would expose all ~17 repo skills.

  Plugin sources are relative path, `github`, `git-subdir` (url or owner/repo), `url` (any git host), `archive` (HTTPS zip), `npm` and `command`. The spine's concrete-source list (GitHub folder at commit, zip/.skill, npm) covers only some. `command` must be rejected, and non-GitHub `url`/`git-subdir` need a rule.
- **Fix:** Replace "hanya folder `skills/`" with: "skills are the folders the Claude Code loader would load for that entry: default `skills/`, plus manifest `skills` paths, or exactly the entry's `skills` list when its source is the marketplace root, or a root `SKILL.md`". Map `github`, `git-subdir` on GitHub and `archive` to the concrete sources. Reject `command` and non-GitHub git hosts with a reason. Update 6.15.
- **Blocks:** 6.15.

### F7 — Low — Deferred and Binds hygiene

- **skills.sh Deferred row:** can be narrowed (see the currency table). Add the open items it hides:
  - search results give `owner/repo@name`, not a folder path, so the resolver must locate `SKILL.md` with a matching `name` in the repo (the CLI scans `''`, `skills/`, `skills/.curated/` and others);
  - some results resolve to non-GitHub sources (well-known `/.well-known/agent-skills` endpoints, the `zapier/connectors` blob host), which the spine's GitHub-only mapping must reject with a reason.
- **Skill ID collisions:** not covered. Two sources can carry the same `name` (the catalog is keyed by ID and replaces silently). The install card should say "replaces skill X from source Y".
- **AD-27 Binds:** it now carries the plain-chat temporary workspace but its Binds were not updated (add R14, epic-skill-pihak-ketiga).
- **AD-20:** the profile is still called `SHELL` while AD-14 says "satu profil". Harmless, but naming it once avoids drift.
- **Other Deferred rows:** "Batas ukuran ... Story 6.13" and "Root ... workspace sementara ... Story 6.17" each have one owner and do not let units diverge. Fine.

## Rubric checklist

| Check | Result |
| --- | --- |
| Divergence points for 6.12-6.18 fixed | Partly. Fixed: one exec path (AD-14, AD-20); no app-held skill credentials (AD-15); instructions from the app's own copy, Pinned (AD-21); `skill_read` READ_ONLY; plain-chat workspace lifecycle (AD-27); packages available in all chats (AD-28). Missing: F1-F6. |
| Each changed Rule enforceable and prevents its divergence | AD-14, AD-15, AD-20 and AD-27 yes. AD-21: no for revision identity (F5) and egress before the card (F1). AD-28: no for pip/npm state and verification (F2, F3). |
| Deferred cannot let two units diverge | The two story-owned rows are fine. The skills.sh row hides resolver rules that 6.14 and 6.15 both need (F7). |
| Ratifies existing code | No for the module graph and port names (F4). Partly for AD-28 mutation rules (F2). Yes for `skill_install` card naming and for TaskRunner-hosted installs. |
| Requirement coverage: R7 | Covered by AD-21 and AD-28. Gaps: F1, F5, F6. |
| Requirement coverage: R8 | Covered by AD-20 (exec card is the approval). The 6.14 "no card without user request" clause is not covered (F1). |
| Requirement coverage: R14 | Covered by AD-27 and AD-28. Gaps: F2, F3 (card binds version and source). |
| Requirement coverage: C8 | Covered by AD-20 and AD-28. F5 should name the residual. |
| Requirement coverage: Epic 6 R1, R2, R4 | R1: F5, F6. R2: F1. R4: covered (AD-21 plus `shell_package_run`). |

## Currency checks

| Claim in spine / tickets | Status | Evidence |
| --- | --- | --- |
| skills.sh name search is reachable from the vercel-labs/skills CLI; "endpoint not officially documented" | **Confirmed, and can be narrowed.** `GET https://skills.sh/api/search?q=<query>[&owner=<gh-owner>]` returns `{skills:[{id, name, installs, source}]}`. The CLI maps a hit to `<source>@<name>` and URL `https://skills.sh/<id>`. It sanitises metadata (treat it as untrusted). For multi-term queries with fewer than 10 hits it re-queries with each term dropped. Base URL is overridable via `SKILLS_API_URL`. Still undocumented as a public API: keep the Epic 5 web fallback. | `vercel-labs/skills` `src/sources/search.ts`, `src/api/search.ts`, v1.10.1 commit b8bd983 |
| skills.sh results map to GitHub folders | **Partly.** `source` is usually `owner/repo`, but the CLI also has a skills.sh blob download path (`/api/...`, `zapier/connectors` self-hosted) and well-known endpoints (`/.well-known/agent-skills/index.json`). The folder path is not in the result; the CLI scans priority prefixes for `SKILL.md`. | `src/sources/blob.ts`, `src/sources/wellknown.ts` |
| Folder content digest | **No spine definition.** Prior art: skills-lock v2 `computedHash` (see F5). | `src/skills/hash.ts`; the repo's own `skills-lock.json` uses it |
| Claude Code marketplace at `.claude-plugin/marketplace.json`; plugin skills in `skills/` | **File location confirmed** (required: `name`, `owner`, `plugins[]` with `name` and `source`). **"Only `skills/`" is incomplete.** Manifest `skills` adds paths; an entry with a root source and a `skills` list loads only those; a root `SKILL.md` is a single-skill plugin. Sources: relative, `github`, `git-subdir`, `url`, `archive`, `npm`, `command`. | code.claude.com/docs/en/plugins-reference; code.claude.com/docs/en/plugin-marketplaces; `anthropics/skills/.claude-plugin/marketplace.json` |
| `.skill` archive format | **Confirmed as a de-facto format, not a formal spec.** Anthropic's skill-creator `package_skill.py` writes `<name>.skill` as a ZIP_DEFLATED zip whose entries are relative to the skill's parent, so it has one top-level `<name>/` folder. It excludes `__pycache__`, `node_modules`, `*.pyc`, `.DS_Store` and a root `evals/`. Plain `.zip` uploads may instead have `SKILL.md` at the root, so the installer must accept both layouts. | `anthropics/skills` `skills/skill-creator/scripts/package_skill.py` |
| Debian npm global prefix `/usr/local` | **Confirmed.** Debian's npm runs global mode with `prefix=/usr/local`, `globalconfig=/etc/npmrc`; modules go to `/usr/local/lib/node_modules`, bins to `/usr/local/bin`; `/usr/lib/nodejs` is reserved for Debian packages. The README is old (it mentions nodejs-legacy) and warns that a global self-update of npm may change the setup. Re-check `npm prefix -g` on the trixie rootfs. | metadata.ftp-master.debian.org npm `stable_README.Debian` |
| Debian pip: PEP 668, `/usr/local`, `--break-system-packages` | **Confirmed in principle.** PEP 668 marks the distro Python (Debian 12 and 13) with `EXTERNALLY-MANAGED`. The local scheme (`/usr/local`) precedes the distro path (`/usr`) on `sys.path`. Installers must not modify or delete files outside their scheme, so shadowing is allowed. `--break-system-packages` is the override; venvs are exempt. Debian's exact "Not uninstalling ... outside environment" behaviour was **not confirmed** from a primary source; the staging-tree diff in F2 makes it moot. The rootfs is `debian-trixie-minbase`; pip and npm are not in minbase and must come from Debian packages first (consistent with 6.18). | packaging.python.org externally-managed-environments spec; `userland/src/main/assets/lumynoid-userland-glibc.properties` |
| PRoot runs package mutations as fake root | **Confirmed in code** (`PROOT_OPTIONS = ["-0", "--link2symlink"]`), so pip and npm global target system prefixes rather than `~/.local`. | `PackagePlans.kt:40` |

## Not findings (checked and fine)

- AD-15: dropping skill credentials matches R7 ("App tidak mengelola akun atau sesi skill") and the 2026-12-09 out-of-scope line.
- AD-18: plain-chat preview from its temporary workspace is consistent with AD-27.
- AD-25: "skill dan lingkungan paket tidak berubah" after a rootfs swap is consistent with storage outside the rootfs.
- AD-27: the separate root for the temporary workspace correctly avoids triggering Epic 2 Project adoption.
- AD-20: the exec card as the R8 approval matches `shell_package_run` being assessed `DESTRUCTIVE`.
- The deployment diagram now shows GitHub, npm, skills.sh, PyPI/npm and PRoot egress. It matches the decisions, but the skills.sh arrow needs F1's rule behind it.
