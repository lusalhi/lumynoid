---
title: 'Story 6.1 — Install and use an instructions-only skill'
type: feature
ticket: '1'
created: '2026-11-27'
status: built
blocked_at: '2026-11-28'
blocked_reason: 'Awaiting owner acceptance on a physical Android handset. Production UI and process-restart checks passed on Redroid API 34.'
baseline_revision: 'dd1b4c195502f80c663986788ca9f9a5ae2b1f58'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

Prove the local skill path end to end: select the bundled `SKILL.md` sample from chat, confirm its identity/version in an app-rendered card, persist the approved revision, then use its instructions in chat after relaunch. Log records the decision and install result in the originating conversation; the installed sample applies to later chats app-wide.

## Boundaries & Constraints

**Always:** Only the user's app action can request installation. Approval applies to the exact captured artifact. Persist its identity, version, full document and SHA-256 together; pin only instructions from committed installs, preserving the project instruction first. Install activity is not model conversation history.

**Never:** No model-visible installer, approval from model text, shell, CLI, package installation, discovery, or downloads. The only source in 6.1 is the bundled instruction-only sample; no arbitrary import. No background replay of an interrupted approval. Multi-skill stress and replacement scenarios belong to 6.3.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected behavior |
|---|---|---|
| Decline or expire | Sample card pending | Log shows the decision; catalog unchanged; no model call |
| Approve | Sample card pending | Write the displayed revision once; record result in Log; no model call |
| Storage failure | Approved snapshot cannot be written | Log shows failure, not success; previous installation remains intact |
| Relaunch | A revision was installed | New chat receives its full instruction body; Log still identifies the approved revision |
| Model attempts install | Tool call or installer-like text | No install approval or mutation |

</frozen-after-approval>

## Code Map

- `core/.../TaskRunner.kt` — app-origin admission can reuse the existing queue, approval expiry and audit events. Model calls are limited to `ToolRegistry.snapshot`; keep installer absent. `ContextAssembler.capture` and `ContextRequest` already keep one prompt across resumes.
- `data/.../Repositories.kt` — existing event types persist without a schema change. `KeystoreSecretStore.kt` shows the app-private `AtomicFile` pattern; skill content does not belong in secret storage.
- `app/.../ChatViewModel.kt`, `MainActivity.kt`, `Screens.kt` — chat menu sends the user intent; use the current chat or persist its draft. `ToolCards.kt` and `ChatRows.kt` already link approval and result to Log by call ID.
- `app/src/androidTest/.../WebSourceConfirmationTest.kt` — existing Android accessibility taps, relaunch and durable Log verification pattern.

## Tasks & Acceptance

**Execution:**
- [x] `core/src/main/kotlin/dev/lusalhi/lumynoid/core/{SkillCatalog,TaskRunner,ContextAssembler}.kt` — add a typed immutable instruction-only artifact/catalog contract; route the app-origin install through existing approval and audit, not through model execution; capture the installed bodies in the pinned group and budget for all of them before history fitting.
- [x] `data/src/main/kotlin/dev/lusalhi/lumynoid/data/InstalledSkillStore.kt` — write atomic catalog records with one active revision per ID; load only SHA-256-matching content in stable ID order. Preserve the previous record on write failure.
- [x] `app/src/main/assets/skills/sample/SKILL.md` and `app/src/main/kotlin/dev/lusalhi/lumynoid/app/{LumynoidApp,ChatViewModel,MainActivity,Screens,ToolCards}.kt` plus `res/values/strings.xml` — wire the bundled file once through the graph and app menu; show name/version on the card without expansion; use existing Log and localized labels.
- [x] `core/src/test/kotlin/dev/lusalhi/lumynoid/core/SkillInstallationTest.kt` and `app/src/androidTest/kotlin/dev/lusalhi/lumynoid/app/SkillInstallationUiTest.kt` — cover the matrix and context overflow with a deterministic provider fixture; keep persistent test state isolated. Update `docs/context-extensions.md` with the shipped capture and sample flow.

**Acceptance Criteria:**
- Given a clean app, when the user opens the sample install from chat and declines, then Log shows Declined and subsequent fixture requests have no sample instruction.
- Given the user approves the card, when the app is relaunched and a new chat is sent to the fixture provider, then the answer contains the marker from `SKILL.md` and the original Log shows a successful installation under the displayed version.
- Given the provider tries to install a skill, when the runner processes it, then it cannot create a card or change the catalog. Given required instructions exceed the context budget, when chat runs, then it fails before a provider request without truncating the sample.

## Implementation Notes

- The installer uses the runner's queue and approval TTL, with audit-only request/result records and no model or CLI dispatch. The app-private catalog writes a synced staging file and atomically renames it into place. If the process dies after publishing but before the result event, the approval remains recorded and recovery marks the task interrupted; it never replays the write.
- Host verification after review: 83 tests passed across the runner, context assembler, catalog, and first-message title regression. Debug and instrumentation APKs built; the packaged `SKILL.md` matches the source byte for byte.
- Android instrumentation compiled, but `connectedDebugAndroidTest` stopped with `No connected devices!` before executing any UI steps. The fixture relaunches its activity and reopens the real database and catalog. The production launch, install, and restart flow still needs device acceptance.

## Plan Change Log

## Review Triage Log

Quick review: 0 high, 5 medium, 2 low, 0 false, 0 maybe-false.

| Finding | Verdict | Evidence and disposition |
|---|---|---|
| Fixture bypasses production startup and draft admission | medium | Device acceptance pending. The fixture exercises production Compose screens, Room, catalog and runner, but wires its own callbacks. `connectedDebugAndroidTest` had no device. |
| Install-only draft took a permanent “Sample skill” title | medium | Fixed. Install saves an untitled chat, and the first real `UserMessage` and its derived title commit together in Room. |
| Notification to the open chat reset its draft key | medium | Fixed. Opening the same conversation keeps its selection; a new action clears old approval focus. |
| Local catalog failure was attributed to the provider | medium | Fixed. Installation uses `SKILL_INSTALL_FAILED` in the chat and Log. |
| Prefix skill IDs were ordered by filename suffix | low | Fixed. Verified artifacts sort by ID; the store test exercises `alpha` before `alpha-beta`. |
| Displayed version could drift from the bundled document | medium | Fixed. Identity/version derive from front matter, are rechecked when reading persisted records, and approval and Log details include the SHA-256. |
| Menu label did not match instructions | low | Fixed. Both use **Install sample skill**. |

## Verification

- `./gradlew :core:test --tests '*SkillInstallationTest' --tests '*ContextAssemblerTest' --tests '*TaskRunnerTest' :data:testDebugUnitTest --tests '*InstalledSkillStoreTest' --tests '*PersistenceTest.anAuditOnlyChatGetsItsTitleFromItsFirstRealMessage' :app:assembleDebug :app:assembleDebugAndroidTest` — host scenarios pass and both APKs compile.
- `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=dev.lusalhi.lumynoid.app.SkillInstallationUiTest` — on Android, tap Decline and Approve, relaunch, verify the fixture response and persisted Log. Record the device result separately from host checks.
- Production device acceptance: in a fresh chat, open **Settings → Install sample skill**. Decline and check **Log**, then repeat and approve. Force-stop and reopen Lumynoid; check the original Log entry and ask for the sample marker from a new chat. This check is separate from the fixture activity and has not run.

## Code Review

### 2026-11-28

Code review complete: 1 decision needed, 6 patches, 0 deferred, 2 rejected. Reviewed `dd1b4c1..1f2a799`.

- [x] [Review][Decision] Unreadable catalog record aborts chat as a server failure — `InstalledSkillStore` propagates catalog I/O errors so `TaskRunner` can stop before provider dispatch. Options:
  - Block chat with an explicit local catalog error.
  - Quarantine the unreadable record and allow chat with a visible warning about omitted instructions.
  - Recommended: block with a local error rather than silently dropping approved instructions.
  - Selected: block chat with an explicit local catalog error.
- [x] [Review][Patch] Preserve unsent text on Android process recreation — saving a draft stores the composer key for its persisted conversation ID; a fresh ViewModel restores that key only for the same conversation.
- [x] [Review][Patch] Separate catalog commit from audit failure — retry missing audit events by their original IDs; do not reinstall or record a false failure. The runner remains available for other tasks.
- [x] [Review][Patch] Make catalog publication durable before reporting success — sync the catalog directory and its parent. Failed replacement preserves the prior revision.
- [x] [Review][Patch] Verify the production draft-to-install flow on Android — the instrumented test drives `MainActivity`, `AgentService`, Room, the real catalog and a loopback fixture provider from an unsaved chat.
- [x] [Review][Patch] Cover Stop during catalog commit — assert one successful result and finish, without a cancellation event, when Stop arrives during the write.
- [x] [Review][Patch] Cover failure during real catalog publication — fail the actual staged rename and verify that reopening returns the exact previous revision.

Initial review verification: scoped `:core:test` and `:data:testDebugUnitTest` passed, including `SkillInstallationTest`, `InstalledSkillStoreTest` and the audit-only chat title test. No Android device acceptance had run at that point.

**Remediation verification:** 81 targeted host tests passed across core, data, and LLM. The Debug APKs built, and `SkillInstallationUiTest#declineThenApprovePersistsSkillAndOriginalLogAcrossRelaunch` passed on an isolated Redroid API 34 instance. The UI run verified Decline, Approve, unchanged draft text, saved-state recreation with a fresh ViewModel, and persisted Log and skill use after relaunch. Physical handset acceptance was not run.

On the same disposable Android instance, an additional production-UI run backgrounded the app, killed its process, and relaunched it. The new PID restored the unsent composer text. The original Log still showed the approved `1.0.0` revision, and a new chat opened with an empty composer.

**Rejected**

- Post-approval expiry action label (low): the action has no result, the approval remains accurately recorded, and the Log shows the terminal expiry separately.
- Revision absent from Log summary (false as a requirement gap): the Log detail retains the ID, version and digest, as required.
