---
title: 'User allows all commands in one chat'
type: feature
ticket: '4'
created: '2026-12-11'
status: done
baseline_revision: 'db7ee64c3c21840447cb5586b63ad39f807d0b5c'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md#ad-29--shell-bebas-dan-proses-latar'
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md#ad-7--gerbang-konfirmasi-milik-runner-default-deny'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Every `shell_exec` and `shell_process_start` call shows a card. A user working through a coding task has to approve dozens of commands one by one.

**Approach:** The card for those two tools offers "Allow all commands in this chat". The runner keeps that grant in memory for the conversation. Later calls of the two tools in that chat run without a card, are marked in the action log, and stop skipping the card once the user revokes the grant, deletes the chat, or the app process dies (AD-7, AD-29).

## Boundaries & Constraints

**Always:**
- `:core`:
  - `ApprovalDecision.APPROVE_FOR_CONVERSATION`.
  - `ApprovalPort.revokeConversationGrant(conversationId)`: plain and non-suspending, so it is safe anywhere.
  - Event fields with default `false`, so old events still decode (AD-19):
    - `ApprovalRequested.conversationGrantOffered`
    - `ApprovalResolved.conversationGrant`
    - `ToolResult.viaConversationGrant`
- The runner offers the grant only when the tool name is `shell_exec` or `shell_process_start` and the task's origin is not Scheduled.
- `resolve(…, APPROVE_FOR_CONVERSATION)` on a request without the offer returns false and records nothing.
- An accepted grant resolves as APPROVED with `conversationGrant = true`. The grant is added to the in-memory set only after that event commits.
- The bypass is in the fresh-call branch of `runToolRound`, never in the resumed-approval branch, and only in a model round. All of these must hold:
  - the tool name is one of the two;
  - the origin is not Scheduled;
  - the conversation is granted;
  - the risk is not DENIED.
- A bypassed call emits no `ApprovalRequested`, and its `ToolResult` has `viaConversationGrant = true`. Other tools in the same batch still pause as today.
- The runner exposes `conversationGrants: StateFlow<Set<String>>` for the UI.
- `RoomConversationPort.stopConversationWork` revokes the grant (the 11.3 comment marks the spot). Revocation reaches `:data` through a lambda. The app must not build the runner just to revoke, because a fresh runner has no grants.
- Card: the third option shows only when `conversationGrantOffered` is true. A closed card resolved with a grant says so.
- Action log: an entry that ran through the grant says it ran without a card because commands are allowed in this chat.
- Chat screen: shows the active grant with Revoke, which calls `revokeConversationGrant`. Revoke takes effect at once; the next shell call shows a card.
- Decision (owner, 2026-12-11), card: Deny and Approve stay as they are. Below them is a full-width text button, "Allow all commands in this chat".
- Decision (owner, 2026-12-11), indicator: a one-line strip above the status row, styled like the 11.3 process strip: an icon, "Commands run without asking in this chat" and a Revoke `SmallPill`. It shows only while the grant is active. When both strips show, it sits below the process strip.
- Reuse the existing Monochrome + Pink components and `Motion.kt`. Strings are English only.

**Never:**
- No persistence of the grant, and no "always allow" for any other tool (AD-7).
- No grant offer in `WorkspaceSetupSheet`.
- No change to risk classes, to the re-check of a resumed approval, or to `skill_install`.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Grant | card for `shell_exec`, user picks Allow all | the call runs; `ApprovalResolved(APPROVED, conversationGrant=true)`; chat A is in `conversationGrants` | none |
| Next command | chat A granted, model calls `shell_exec` or `shell_process_start` | runs with no `ApprovalRequested`; `ToolResult.viaConversationGrant=true` | none |
| Other chat | chat A granted, chat B calls `shell_exec` | card as today | none |
| Other tool | chat A granted, a different DESTRUCTIVE or EGRESS tool | card as today | none |
| Same batch | granted chat, batch of `shell_exec` + other DESTRUCTIVE tool | `shell_exec` runs, the other pauses | none |
| Denied | granted chat, `shell_exec` that assesses DENIED | denied as today | TOOL_DENIED |
| Not offered | `APPROVE_FOR_CONVERSATION` on a non-shell card | `resolve` returns false; still pending | nothing recorded |
| Scheduled | task with Scheduled origin | never offered, never bypassed | none |
| Write fails | `ApprovalResolved` write fails | no grant until the retry commits | retry as today |
| Revoke | user taps Revoke | the next shell call shows a card | none |
| Delete chat | granted chat deleted | grant gone (via `stopConversationWork`) | as 11.3 |

</frozen-after-approval>

## Code Map

- `core/.../Ports.kt:423-428` -- `ApprovalDecision`, `ApprovalPort`; `TaskRunner` is the only implementer.
- `core/.../TaskEvent.kt:137,179,188` -- `ToolResult`, `ApprovalRequested`, `ApprovalResolved`. `TaskEventJson` (:232) does not encode defaults; follow the `auditOnly` precedent.
- `core/.../TaskRunner.kt`:
  - :35 `PendingApproval`.
  - :105 `WaitingApproval`: store the offer flag here.
  - :127-135 locks and maps; add the grant set and its `StateFlow`.
  - :327 `resolve`: map the new decision, reject it without the offer.
  - :441 `publishApproval`: set the offer from `paused.call.call.name` and `task.request.origin`.
  - :495 `resolveWaiting`: builds `ApprovalResolved` at :508 and reuses `waiting.resolution` on retry. Add the grant after `appendOrConfirm`.
  - :829 `runToolRound`: the fresh-call `when(risk)` is at :868. The `ToolResult` is built at :896.
  - :864: the audit-only round (`model == null`) stays as is.
  - :1099 `SHELL_EXEC` constant; add `SHELL_PROCESS_START`.
- `data/.../Repositories.kt:239-345` -- `RoomConversationPort`. The `processes` lambda param is the pattern; `stopConversationWork` is at :345. `RoomProjectPort` already calls it.
- `data/.../LumynoidData.kt` -- add `revokeShellGrant: (String) -> Unit = {}` beside `processes`.
- `app/.../LumynoidApp.kt:63-71,201` -- wire the lambda. `runner` is `by lazy`: keep the `Lazy` handle and call revoke only if it is initialized.
- `app/.../ChatViewModel.kt` -- `approvals` reads `agent.runner` with a `graph.runner` fallback (:150); read grants the same way. Add `ChatState.shellGrant` and `revokeShellGrant()`. `resolveApproval` is at :397.
- `app/.../ToolCards.kt:495-564` -- `ApprovalCard`; the Deny/Approve row is at :553.
- `app/.../ChatRows.kt:106,187-254` -- `ActionLogRow.Action` and `actionLogRows`; `ActionLogScreen.kt:129,206` renders them.
- `app/.../Screens.kt` ~:300 and `BackgroundProcessList.kt` `ProcessStripRow` -- the chat strip area.
- Tests:
  - `core/.../TaskRunnerTest.kt`: `FixtureTool` (:72), `runnerTest` (:143), the approval pattern (:308-327), `registryFor` (:1794).
  - `app/.../ToolCardsTest.kt:78-100`, `ActionLogTest.kt`.
  - `data/.../ConversationProcessCleanupTest.kt`, `PersistenceTest.kt`.

## Tasks & Acceptance

**Execution:**
- [x] `core/.../Ports.kt`, `TaskEvent.kt` -- the decision, the port member, the three defaulted fields.
- [x] `core/.../TaskRunner.kt` -- the offer, `resolve` rejection, the grant after commit, the bypass, `conversationGrants`, revoke.
- [x] `data/.../Repositories.kt`, `LumynoidData.kt` -- the lambda; `stopConversationWork` revokes before `stopFor`.
- [x] `app/.../LumynoidApp.kt` -- the lambda, guarded by `Lazy.isInitialized()`.
- [x] `app/.../ChatViewModel.kt`, `ToolCards.kt`, `ChatRows.kt`, `ActionLogScreen.kt`, `Screens.kt`, `strings.xml` -- the third option, the grant indicator with Revoke, and the log marker.
- [x] Tests:
  - `TaskRunnerTest`: every matrix row except Delete chat.
  - `ConversationProcessCleanupTest`: delete and project delete revoke the grant.
  - `PersistenceTest`: an old event without the fields decodes, and a new one round-trips.
  - `ToolCardsTest` / `ActionLogTest`: the option shows only when offered; the log marker.

**Acceptance Criteria:**
- Given a chat where the user picked Allow all, when the agent runs three more commands, then no card appears and each shows in the action log as run under the chat's permission.
- Given a granted chat, when the user taps Revoke, then the indicator disappears and the next command shows a card.
- Given the build, when the unit tests, the 3 debug APK builds and verify-apk run, then they pass.

## Implementation Notes

- Card's third option uses the existing `TextAction` (full width, `text2`), not a Material `TextButton`. Grant strip is `ShellGrantStrip` in `Screens.kt` (terminal icon, label, `SmallPill` Revoke), placed after the process strip.
- `LumynoidApp.runner` is now a `private val runnerHandle: Lazy<TaskRunner>` plus `val runner get() = runnerHandle.value`; the revoke lambda checks `isInitialized()`.
- A resolve whose stored resolution (kept after a write of unknown outcome) disagrees about the grant returns false; the stored resolution wins.
- The bypass flags `viaConversationGrant` only when it replaced a card (risk would have paused); a shell call assessed READ_ONLY/LOCAL_WRITE runs as before and is not flagged.
- Scheduled test can only show that the registry hides the shell tools from a scheduled task; the runner's own origin guard in `offersConversationGrant`/`grantCovers` is not reachable from a test.
- An aborted chat delete (busy race after `stopConversationWork`) still revokes the grant: safe side, left as is.
- Card, strip and log marker are covered at the data level (row fields, label mapping); the Compose rendering is for the phone check.

## Plan Change Log

## Review Triage Log

Quick lens: omp openai-codex/gpt-6.2-sol (high), loop 0. 4 findings: 2 patched, 2 rejected.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | A grant write still pending can undo a later Revoke | low | reject | Revoke is only shown while the chat is already granted. A granted chat never gets a new grant-offered card: shell calls bypass, and a task has one card at a time. Chat delete needs an idle chat, and a pending card is not idle. Only the write-retry window remains, and the fix needs a generation counter. |
| 2 | A chat deleted after a grant made between phases keeps the grant in memory | low | patch | `stopConversationWork` revokes before phase 3. A task admitted between phases can grant again. The fix also revokes in `deleteOwnedData` after the row is gone. |
| 3 | The grant strip and Revoke can refer to different chats on a switch | low | patch | `chatGrant` used `openChatId`, separate from the header's `conversationId`, and Revoke read `conversation.value.id`. The fix derives the grant from `chat.conversationId` inside `state` and revokes `state.value.conversationId`. |
| 4 | `ToolCardsTest` does not prove the third option's visibility | low | reject | The card shows the option behind a single `if (row.event.conversationGrantOffered)`. The runner rejects an unoffered grant (tested). Proving visibility needs a Compose UI test; the epic-end phone check covers it. |

## Design Notes

The bypass sits in the fresh-call branch because a resumed call already has its own approval, and the re-check there compares risk and description. Recording the grant only after `ApprovalResolved` commits keeps memory and the event log in step: a crash before the commit leaves neither.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success.
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.

**Manual checks:**
- Owner phone check at the end of Epic 11 (CI debug APK):
  - After Allow all, the next commands run without a card and are logged.
  - Another chat still asks.
  - After a force stop or a revoke, the card returns.

**Result (2026-12-11):** the owner ran these checks on the CI debug APK from run 48708412245 and reported that they pass. No per-check details were recorded.
