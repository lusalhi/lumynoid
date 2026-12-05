---
title: 'Story 6.9 — Install a skill by name or link from chat'
type: feature
ticket: 9
created: '2026-12-05'
status: built
baseline_revision: '800284654c9cba7e63090884b21dd34eb7620a73'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Chat can install a known HTTPS archive but cannot find a skill by name.

**Approach:** Offer **Install skill by name or link** in chat. A name uses approved web search and a user-picked source. A direct link skips search. Both use the existing revision-bound install card.

## Boundaries & Constraints

**Always:** An explicit chat UI action starts discovery. Approve the exact query and destination before every search attempt. Only a user-selected, supported public HTTPS archive is downloaded; verify `SKILL.md`, matching package metadata, and the archive digest before showing the install card. Approve publishes only the inspected snapshot.

**Never:** No model call, model tool, auto-install, commands from search text, redirect, new archive format, dependency resolution, lifecycle script, or install-triggered runtime prompt. Do not expand 6.11 permissions or change normal browsing.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Name search | Multiple returned sources | Show eligible exact URLs; fetch only the selected source | Empty or unsupported results explain why nothing was installed |
| Search consent | Decline, cancel, expiry, or changed destination | No dispatch under that approval; stop | Technical failure alone can offer the next destination's own card |
| Direct link | Supported URL or malformed/unsafe link | Valid URL goes straight to archive verification, with no search query | Never send a rejected link as a name query |
| Archive or chat changes | Invalid metadata, unsupported dependencies, stale selection, changed bytes | No install from invalid or stale input; Approve never re-downloads | Explain verification failure; cancellation leaves the catalog unchanged |

</frozen-after-approval>

## Code Map

- `core/src/main/kotlin/dev/lusalhi/lumynoid/core/TaskRunner.kt`: `PreparedCall`, `ToolRound`, and `pauseForBackup` implement audited approvals and fallback. `submitSkillInstall` already accepts an immutable proposal outside the model. `Tool.kt` defines task-scoped tools and `ToolOutcome.sourceUrls`.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/web/WebTools.kt`: `SearchAttempt` rechecks route configuration at dispatch and bounds result URLs. Keep `WebSearchRoute` and backend selection unchanged.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/`: `Screens.kt` has the existing URL dialog; `MainActivity.kt` wires it; `ChatViewModel.kt` uses `pickerScope` and `submitConversationAction`; `skill/SkillDownloads.kt` owns bounded public HTTPS proposals. `ToolCards.kt` already renders the approval fields.

## Tasks & Acceptance

**Execution:**
- [x] `core/src/main/kotlin/dev/lusalhi/lumynoid/core/TaskRunner.kt` and `app/src/main/kotlin/dev/lusalhi/lumynoid/app/{LumynoidApp,web/WebTools}.kt` — reuse the audited web search approval, recheck and fallback path without a model turn.
- [x] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/{ChatViewModel,MainActivity,Screens}.kt`, `app/src/main/res/values/strings.xml` and `app/src/main/kotlin/dev/lusalhi/lumynoid/app/skill/SkillDownloads.kt` — replace the chat URL entry with name-or-link input and a task-scoped source picker. Reuse the proposal and install card.
- [x] `core/src/test/kotlin/dev/lusalhi/lumynoid/core/TaskRunnerTest.kt`, `app/src/test/kotlin/dev/lusalhi/lumynoid/app/SkillEgressTest.kt`, `app/src/androidTest/kotlin/dev/lusalhi/lumynoid/app/SkillDiscoveryUiTest.kt`, and `docs/context-extensions.md` — cover failed approvals, unsafe sources, archive mismatches, and real Android selection and install actions.

**Acceptance Criteria:**
- Given a name with distinct fixture sources, when the user approves search and picks one, then only its archive is fetched and one install card shows its source, revision, digest, and permissions. Approve stores that exact revision; Decline leaves the catalog unchanged.
- Given a valid direct link, when submitted from chat, then no search or model request occurs and the same card gates installation. Given a declined search or untrusted result text requesting installation, no archive is fetched without a real user choice.

## Implementation Notes

- Search results are structured audit data only. Only a selection in the originating chat can fetch an archive; neither model output nor a search snippet creates an install proposal.

## Plan Change Log

## Review Triage Log

Quick pass: 1 high, 8 medium. All patched within the approved scope.

| Finding | Verdict | Evidence and resolution |
|---|---|---|
| Expiry during a suspended Brave key lookup | High | Before egress, the approved search now checks the same monotonic deadline as the card. |
| Unusable results could trigger fallback | Medium | Discovery finishes with no candidates on a successful response; only technical failure continues the route. |
| Displayed candidate could differ from request URL | Medium | The picker displays and passes the exact canonical URL the downloader uses. |
| Transient audit loss after dispatch | Medium | Discovery retries the result audit, not the query. |
| The same chat could lose results while showing its log | Medium | Request ownership now follows the originating chat, not its visible screen. The picker only accepts a decision in chat. |
| Dotted scoped package name treated as a URL | Medium | The request recognizes scoped npm names with a dotted package segment. |
| Ordinary HTML results offered as archives | Medium | Suggestions are archive links; direct links may omit the suffix and still undergo verification. |
| Stale request could persist an empty draft | Medium | Delay creation until the agent binds; remove an unused row created by a stale request. |
| Fixture did not isolate a chat switch | Medium | It uses production screen routing and switches chats with a live chooser; previous choices cannot start a download. |

## Verification

- `./gradlew :core:test --tests '*TaskRunnerTest' --tests '*SkillInstallationTest' :app:testDebugUnitTest --tests '*WebBrowsingTest' --tests '*WebSearchFallbackTest' --tests '*SkillEgressTest' --tests '*ToolCardsTest'` — scoped gate, route, snapshot and card regressions pass.
- `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=dev.lusalhi.lumynoid.app.SkillDiscoveryUiTest,dev.lusalhi.lumynoid.app.SkillInstallationUiTest` — verify Android name/link, approval, selection/cancellation, invalid source/dependency and artifact-swap cases with request counts and catalog state.

**Observed:** The final scoped `:core:test` and `:app:testDebugUnitTest` run passed 169/169. Besides the plan filters, it exercised `SkillRunTest`, `ContextAssemblerTest`, and `ActionLogTest`. The Android fixture passed together with sample/local installation, project-chat submission, and browsing/source confirmation: 5/5 on Redroid Android 14 arm64. No skips.

The Android APK used the verified pinned native runtime cache: manifests and asset digests matched, and all 12 runtime ELFs matched the baseline debug APK. No physical handset or signed-release acceptance was run here; signed-APK acceptance is Story 6.8.
