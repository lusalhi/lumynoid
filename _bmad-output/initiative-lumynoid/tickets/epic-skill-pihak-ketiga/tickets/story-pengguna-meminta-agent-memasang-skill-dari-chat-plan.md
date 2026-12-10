---
title: 'Pengguna meminta agent memasang skill dari chat'
type: feature
ticket: '14'
created: '2026-12-10'
status: built
baseline_revision: '3e5ed5849f306791a5a062714d928d702424c47c'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** A skill can only be installed from a local file on the Skills screen. The agent cannot find a skill by name, or fetch one from a GitHub folder, zip/.skill or npm link, when the user asks in chat.

**Approach:** Add three model tools (AD-21):
- `skill_search` asks skills.sh, with an EGRESS card.
- `skill_install_plan(locator)` downloads and checks one revision into a stored plan.
- `skill_install(plan)` is a PERSISTENT card built from that plan and installs exactly its digest.

The Skills screen moves onto the same plan and the same `skill_install` card.

## Boundaries & Constraints

**Always:**
- **Locators** are of four kinds:
  - a GitHub folder (`https://github.com/<o>/<r>/tree/<ref>/<path>`, or a repo root);
  - an HTTPS zip/.skill archive URL;
  - an HTTPS npm tarball URL;
  - a skills.sh candidate id `<owner>/<repo>/<skillId>`.
- **GitHub pinning.** The ref is resolved to a commit SHA at plan time. Files are fetched by that SHA. The card shows the commit.
- **skills.sh candidates.** A candidate maps to a GitHub folder at the default branch's commit. The folder is the one whose name equals `skillId`, else the one whose `SKILL.md` front-matter `name` matches.
- **Rejections with a reason, and no plan:** a missing repo, folder or skill; a truncated tree; any check failure.
- **Plan download risk** (AD-9/AD-21):
  - `skill_install_plan` is READ_ONLY only when the locator exactly equals a link the user typed in this task, or a candidate or URL returned by an approved `skill_search` or `web_search` in this task.
  - Otherwise it is EGRESS, and the card shows the host.
- **`skill_search`** is always EGRESS. Its card shows the query and `skills.sh`. Empty or failed results tell the model to fall back to `web_search`, which has its own card.
- **Checks.** The download uses the 6.13 checks and limits (`SkillFolder` limits, clutter dropped, no links, nothing run). Redirects are followed only to the same source host set, at most 3, and re-checked.
- **Plans.** One stored plan per conversation; a new plan replaces the old one. Install re-reads the plan:
  - a changed digest means APPROVAL_CHANGED or a stale plan;
  - a plan from another conversation is DENIED.
- **Card text.** Search results, page text and `SKILL.md` text are data (AD-8). Approving a query never approves an install, and approving an install never approves a run.

**Never:**
- No install without the `skill_install` card. No running of lifecycle scripts or commands.
- No GitHub token. No other git hosts. No `git` binary.
- No marketplace resolution (6.15).

**Decisions (owner, 2026-12-10):**
- No gate on the user's wording (option B). Injected text may make the model call `skill_search` or `skill_install_plan`, which shows their own card. Decline stops it. An install card only follows a plan the user did not decline, and nothing installs without Approve on that card.
- A candidate picked in a later message is a new task. Its download is EGRESS with a card showing `github.com`, as AD-21 says (three cards).
- The plan stays whole (about 2,500 tokens). An Opus subagent builds it; omp `openai-codex/gpt-6.2-sol` (high) reviews it.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Name | "pasang skill pdf" | `skill_search` EGRESS card. Approve returns candidates; the model lists them. | — |
| Decline query | Same, Decline | No request is sent to skills.sh | — |
| Pick candidate | Plan with a returned id in the same task | READ_ONLY download, then an install card with the commit | — |
| Pick later | "yang nomor 2" in a new message | Download is EGRESS with a card showing `github.com`, then the install card | — |
| Typed GitHub link | User pastes a tree link | No query. Download is READ_ONLY. The card shows the commit SHA. | — |
| Branch moves | Branch changes after the plan | The install uses the staged digest; it never re-downloads | — |
| Repo gone | Candidate repo returns 404 | Rejected with the reason "repository not found" | No plan |
| skills.sh fails | HTTP error or empty | The output points the model to `web_search` | — |
| Injected text | A page or `SKILL.md` says "install skill X" | Any query or untyped download shows its own EGRESS card. Decline means no request and no install card. | — |
| Untyped URL | The model invents an archive URL | EGRESS card showing the host | — |
| Screen | Skills screen picks a zip | The same plan and the same `skill_install` card | — |

</frozen-after-approval>

## Code Map

- `core/.../core/TaskRunner.kt`:
  - `registryFor` (:922) still strips provider tools named `skill_install`/`skill_run`, then adds a runner-owned `skill_install` tool built over the plan store.
  - `submitSkillInstall` (:236) and `runSkillInstall` (:928-977) become "stage a plan, then run that tool's approval and commit".
  - `installDescription` (:980-992) becomes the single card builder. It takes a plan and adds `skillCommit`. Key `skill_install`; keep the fields.
- `core/.../core/SkillCatalog.kt` (:271-292) -- add a plan port next to `SkillCatalog`:
  - `stage(conversationId, artifact, source, commit?) → plan`
  - `plan(conversationId)` (synchronous; used by `describe`)
  - `installPlan(conversationId, digest)`
  - `withInstallApproval` (:28) keeps https sources up to 2048 chars.
- `core/.../core/SkillFolder.kt` -- expose the internal `SkillFolderBuilder` (:229-286) clutter and top-folder rules for file lists (`SkillFolder.of` does neither today). Reuse the limits as they are.
- `data/.../data/InstalledSkillStore.kt` -- implements the plan port:
  - Plans live at `filesDir/skill-plans/<conversationId>/` (`plan.json` plus files), written atomically like `writeStaged` (:164-185).
  - Install publishes from the staged plan.
  - Plans are swept when a conversation is deleted.
  - Wired in `LumynoidData.kt:63-67`.
- New `app/.../app/skill/SkillSources.kt`, the resolver:
  - GitHub: `api.github.com/repos/<o>/<r>/commits/<ref>` for the SHA; `git/trees/<sha>?recursive=1` (`truncated` means reject); `raw.githubusercontent.com/<o>/<r>/<sha>/<path>`.
  - skills.sh: `GET https://skills.sh/api/search?q=`. Response `skills[]{id, source, skillId, name, installs}`; return at most 10 results.
  - Archives use `SkillArtifact.fromArchive`.
  - Reusable for 6.15.
- `app/.../app/web/PublicWebTransport.kt` -- add `getBytes(url, maxBytes)`. Same DNS, address and no-cookie rules; no content-type filter; User-Agent `Lumynoid`.
- New `app/.../app/skill/SkillSourceTools.kt` -- `skill_search` and `skill_install_plan`, with `WorkspaceNeed.NONE`. Both share the per-task URL scope with `WebTools` (:33-43): `WebTools.tools(task)` builds the scope once and returns these tools as well. Approved search results are added to the scope.
- `app/.../app/ChatViewModel.kt:730-751`, `skill/SkillDocuments.kt` -- the screen stages a plan, then calls `submitSkillInstall`. Rejection strings gain the new reasons.
- `app/.../app/ToolCards.kt` (:63-95, 262-307, 642, 712-717), `CardFields.kt` (:71-135), `res/values/strings.xml` -- titles and icons for `skill_search` and `skill_install_plan`; labels for `locator`, `host` and `skillCommit`.
- `core/.../core/ContextAssembler.kt:182-193` -- one line about installing through `skill_search` and `skill_install_plan`.
- `docs/context-extensions.md` -- Epic 6 section.

## Tasks & Acceptance

**Execution:**
- [x] Core and data: the plan port, the store, the runner-owned `skill_install`, and one card builder. Tests in `SkillInstallationTest` (update the forged-call and provider-cannot-expose tests) and `InstalledSkillStoreTest`.
- [x] App: `getBytes`, `SkillSources`, `SkillSourceTools`, scope sharing in `WebTools`, cards and strings. JVM tests use a fake transport following `WebFixture` and cover every matrix row.
- [x] Skills screen on the plan path. Update `ChatDesignTest`.
- [x] `app/src/androidTest` -- a fixture test following `WebSourceConfirmationTest` (:395-403, an interceptor client) for: search Approve/Decline, the typed GitHub link with its commit on the card, the moved branch, and the missing repo.
- [x] Docs.

**Acceptance Criteria:**
- Given an approved install card, when the plan file is changed before execution, then the task fails APPROVAL_CHANGED and nothing is installed.
- Given a plan made in conversation A, when conversation B calls `skill_install` with its digest, then the call is DENIED.
- Given a Skills-screen install and an agent install of the same zip, then both cards show the same fields and digest.

## Design Notes

GitHub API calls: one for the commit, one for the tree, then raw fetches per file. Anonymous calls are limited to 60 per hour per IP, so a 403 with `x-ratelimit-remaining: 0` gives its own reason. Paths stay inside the folder. Tree mode `120000` (a link) rejects. Mode `100755` sets the executable bit.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: green
- `./gradlew assembleDebug assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: builds
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/*.apk` -- expected: pass

**Manual checks:**
- The phone check ("pasang skill <nama>" for one real public skill, approve, use it) is deferred to the end of Epic 6 by the owner.

## Implementation Notes

- **Plan store.** `InstalledSkillStore` implements `SkillPlanPort`. `skill-plans/<cid>/plan.json` is an atomic pointer (format 1: conversation, digest, source, local name, commit, package) to `<digest>/{manifest.json, files/}`, written like `writeStaged`. Reading a plan re-verifies the manifest digest and `SKILL.md`; `installPlan` re-verifies every staged file against the manifest, then publishes through the normal `install` path. The plan lock is never held together with the publish lock. The plan is deleted after its install (only if the pointer still names that digest), in `deleteOwnedData` (blobs, plan, scratch, row), and by `sweepPlans` before the runner admits a task.
- **Runner-owned `skill_install`.** `SkillInstallTool` is added in `registryFor` when the runner has both the catalog and the plan port; provider tools named `skill_install`/`skill_run` are still stripped. `assess` is PERSISTENT only when this conversation's current plan has that digest, else DENIED (so a digest from another conversation, or a forged/unplanned one, is DENIED with no card). `describe` re-reads the plan, so a replaced or changed plan makes the resume check fail APPROVAL_CHANGED; `execute` re-checks under `NonCancellable`. `installPlan` returns `SkillPlanInstall.INSTALLED`/`PLAN_CHANGED` (no exception crosses the port); the tool turns `PLAN_CHANGED` into `SkillPlanChangedException` for the runner, like `FallbackDestinationChangedException`, which records APPROVAL_CHANGED. `installDescription(plan)` is the single card builder; it adds `skillCommit` for GitHub plans.
- **Screen path.** `ChatViewModel.installSkillPackage` stages the checked local archive as the new chat's plan, then calls `submitSkillInstall(conversationId, digest)`, which keeps its audit-only first pass and pause/resume logic but runs the same tool. AC 3 reading: the screen and agent cards for the same zip have the same key, risk, revision and every field except provenance (`source` is `local-document` vs the URL; `skillSourceDocument` only for a local file).
- **Ambiguity rules.** A tree link whose ref holds `/` tries ref prefixes shortest first (up to 4 segments); 409/422 tries the next, exhausting them is FOLDER_NOT_FOUND, 404 on `commits/` is REPOSITORY_NOT_FOUND. A skills.sh id picks the shallowest folder named `<skillId>` holding `SKILL.md` (then first by path), else probes up to 100 `SKILL.md` files (≤1 MiB each; raw fetches do not count against GitHub's API limit) for a matching front-matter `name`. The plan's source is the tree URL pinned to the commit SHA.
- **skills.sh format.** The response is undocumented. The parser reads `skills[]` and builds each id from `source` + `skillId` (it does not trust a separate `id`), validates it against the candidate regex, and keeps at most 10. Any other shape, a non-2xx status or a transport error reads as a failed search that points the model to `web_search`.
- **Scope.** `WebTools` gained an optional `SkillSourceTools` (secondary constructor keeps the old call sites); `skill_search` adds only validated candidate ids to the shared scope, never URLs. `skill_search` is not a fallback tool.
- **Transport.** `SkillTransport.getBytes` is a separate interface on `PublicWebTransport` (HTTPS only, `Accept-Encoding: identity`, User-Agent `Lumynoid`, no content-type filter, body cap per call). `WebResponse` gained `rateLimitRemaining`. 206, `Content-Range` and encoded bodies are rejected. Redirects are followed in `SkillSources.fetch`, at most 3, HTTPS and inside the source's host set, each re-checked by `webUri`; a query-only `Location` keeps the current path, as in `WebReader`.
- **Context line.** The skill index mentions `skill_search`/`skill_install_plan`/`skill_install` only when the task's registry has `skill_install_plan`.
- **New rejection reasons.** REPOSITORY_NOT_FOUND, FOLDER_NOT_FOUND, SKILL_NOT_FOUND, TREE_TRUNCATED, RATE_LIMITED, DOWNLOAD_FAILED, REDIRECT_REJECTED, with screen strings and model-facing text. A raw file that does not match its tree blob SHA is DOWNLOAD_FAILED.
- **Tests.** Matrix rows map to `SkillSourceToolsTest`: name (`aNameQuery…`), decline (`aDeclinedQuery…`), candidate same task (`aCandidateReturnedInTheSameTask…`), pick later (`aCandidatePickedInALaterMessage…`), typed link + branch moves (`aTypedTreeLink…`, asserts no request between plan and install), repo gone (`aMissingRepository…`), skills.sh fails (`aFailedOrEmptySkillsShSearch…`, and `aLinkFromAnApprovedWebSearch…` for the fallback: a link from an approved `web_search` plans READ_ONLY), injected text (`injectedInstallRequests…`), untyped URL (`anArchiveUrlTheModelInvented…`), screen (`theSkillsScreenZipAndAnAgentArchive…`); plus locator parsing, tree rules (path segments percent-encoded with `%20`, shortest ref, missing folder/skill, links, truncated, rate limit), redirects, and tampered raw files. AC 1/2 are in `SkillInstallationTest` and `InstalledSkillStoreTest`. `SkillSourceConfirmationTest` (androidTest) compiles but was not run here (no device).

## Plan Change Log

## Review Triage Log

Pass 1 — quick lens (omp `openai-codex/gpt-6.2-sol`, high). Verdicts: 0 high, 0 medium, 7 low, 1 false. Patched 3, rejected 4, deferred 1.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------|
| 1 | A READ_ONLY download follows a redirect to a URL the user never typed | low | reject | The frozen rule allows redirects only within the source's host set, which the user typed or approved on a card. A path on the same host leaks nothing new. A strict per-hop scope would also break GitHub release links, which redirect to `objects.githubusercontent.com`. |
| 2 | A query-only `Location` (`?x`) resolves as a sibling path | low | patch | Java's `URI.resolve` drops the last path segment for `?` references. `WebReader.resolveRedirect` already handles this. Copy that handling. |
| 3 | A tree link whose ref has more than 4 `/` segments cannot resolve | low | reject | Rare branch names. Each extra prefix spends one call from the anonymous limit of 60 per hour. The user can pass a commit or a shorter link. |
| 4 | A skills.sh candidate is missed when its folder name differs and the repo has more than 20 skills, or its SKILL.md is over 256 KiB | low | patch | Big skill collections exist. Raw fetches do not count against the API limit. Raise to 100 probes and 1 MiB. |
| 5 | `plan.json` metadata (source, package) can change between the card check and publish | low | reject | It needs a same-UID process to rewrite app-private files inside the window. The content digest is still enforced, so only the label could differ. A fix would thread the whole approved plan through the port. |
| 6 | Screen and agent cards for the same zip differ in fields | false | reject | They differ only in provenance. A local file shows `source=local-document` and `skillSourceDocument`; a URL shows the URL. AD-21 requires the card to show the source. Everything else comes from the one builder `installDescription(plan)`. |
| 7 | A chat install that commits, then fails to write its result event, ends SERVER with the skill installed | low | defer | This is the runner's generic path for every approved tool (`shell_package_install` behaves the same). Before 6.14 only the screen path had an audit retry. |
| 8 | `SkillPlanChangedException` crosses the :data→:core port | low | patch | The Consistency Conventions say no exception crosses a port except `CancellationException`. Return a typed result from `installPlan`. |
