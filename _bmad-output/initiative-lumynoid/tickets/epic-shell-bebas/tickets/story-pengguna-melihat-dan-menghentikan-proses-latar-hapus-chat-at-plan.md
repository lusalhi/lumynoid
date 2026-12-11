---
title: 'User sees and stops background processes; deleting a chat or project stops them'
type: feature
ticket: '3'
created: '2026-12-10'
status: done
baseline_revision: '44869aa5cac46eea5f9e0c37201c5302105fa92c'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md#ad-29--shell-bebas-dan-proses-latar'
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md#ad-27--project-memiliki-workspace-percakapan-memiliki-riwayat'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Background processes from 11.2 are invisible to the user except as a count in the notification. Deleting a chat or a project leaves its processes running and deletes the workspace under them.

**Approach:** The chat screen lists that conversation's processes from `BackgroundProcessPort`: command, status, a read-only log tail, and Stop. It is not a terminal (AD-24). Deleting a plain chat, a project chat or a project goes through one cleanup per conversation. Inside the AD-27 gate the cleanup blocks new starts. Outside the gate it stops the processes and waits for them. Only then are the workspace and data deleted, and the conversation's entries and logs forgotten (AD-29).

## Boundaries & Constraints

**Always:**
- Port additions in `:core`:
  - `blockStarts(conversationId)` and `unblockStarts(conversationId)`: plain, non-suspending calls that are safe inside the gate.
  - `forget(conversationId)`: removes the conversation's ended entries from `processes` and deletes their log files.
  - `logTail(conversationId, processId): String?`: the last 8 KiB, UTF-8-safe, with host paths redacted the same way as the tool. Null when the process is not that conversation's.
- `reserve` refuses a blocked conversation with a model message ("This chat is being deleted. Nothing was started.").
- Plain chat delete has three phases:
  1. Inside the gate: today's deletable checks (idle, resolved scope, no schedule); only if they pass, `blockStarts`.
  2. Outside the gate: `stopFor(id, CHAT_DELETED)`, awaited.
  3. The existing `deleteWhenIdle` data deletion, then `forget`.
  If phase 3 finds the chat busy, or any phase throws, `unblockStarts` runs and the result is as today (busy or failed).
- Project delete:
  - In the same gate section that records `DELETING`, `blockStarts` for every member chat. This also applies when an interrupted deletion resumes.
  - Then `stopFor(chat, PROJECT_DELETED)` for every member, awaited, before any chat data and before `deleteWorkspace`.
  - Then each chat's data plus `forget`.
  - All steps can be repeated.
- One function per conversation, in `:data`, carries the stop step (and the 11.4 grant revoke): `stopConversationWork(id, reason)`. Both delete paths use it.
- `:data` gets the port through a lambda that reads `AppGraph.backgroundProcesses` when called. It never captures the `Empty` port and never forces `UserlandRuntime.create` while the graph is built.
- Process list UI:
  - The list shows the open conversation's entries in start order: command (one line, ellipsized; full text in the expanded row), status (Running / Exited code / Stopped reason), declared port, and Stop only while Running.
  - The log tail refreshes about every second while the list is open, as selectable read-only monospace text.
  - Stop calls `stop(processId, USER)`.
  - Use existing Monochrome + Pink components and `Motion.kt`; English strings only.
  - Decision (owner, 2026-12-10): layout is a one-line strip above the status row, shown only when the chat has processes: a dot, "2 background processes running" (or "Background processes: 1 ended"), and a chevron. Tapping it opens a `LumynoidBottomSheet` with one row per process; a row expands to show its log tail.

**Never:**
- No input to a process, no terminal, no restart (AD-24, AD-29).
- No per-chat grant (11.4), no preview button (11.5), no FGS or notification changes.
- No waiting for a process while the admission gate is held.
- No new `TaskRunner` state; the block lives in the registry.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| List | chat with 1 RUNNING, 1 EXITED(1) | both shown; Stop only on RUNNING | none |
| Other chat | processes of chat B | not shown in chat A; `logTail` for A returns null | none |
| User Stop | tap Stop | STOPPED(USER); Stop disappears | stopping twice is a no-op |
| Delete plain chat | idle, 1 RUNNING | block → stop (CHAT_DELETED) → scratch, data → entries and log gone | delete failure: unblock, toast as today |
| Start during delete | `reserve` for a blocked chat | refused, nothing started | succeeded=false |
| Chat busy | task pending at phase 1 | nothing stopped, nothing blocked | busy toast as today |
| Scheduled chat | chat referenced by a schedule | nothing stopped | scheduled toast as today |
| Busy at phase 3 | task admitted between phases | processes already stopped, data kept, unblocked | busy toast |
| Delete project chat | member chat with a process | stopped (CHAT_DELETED), workspace kept | as today |
| Delete project | 2 chats with processes | all stopped (PROJECT_DELETED) before chat data and workspace | resumable |

</frozen-after-approval>

## Code Map

- `core/.../Ports.kt:431-476` -- `StopReason`, `ProcessStatus`, `BackgroundProcess`, `BackgroundProcessPort` and `EmptyBackgroundProcessPort`: add the four members, with no-ops in Empty.
- `userland/.../BackgroundProcesses.kt` -- `reserve` (line 117) checks a `blocked` set under `lock`. `stopMatching` already marks pending reservations. Add `forget`: drop entries whose status is not Running, then delete their logs outside the lock. Add `logTail` via `entry.log.read(null, 8 KiB)` and a `redact` constructor parameter.
- `userland/.../UserlandRuntime.kt:69-72` -- the registry is built here; pass `redactHostPaths`.
- `userland/.../BackgroundProcessTools.kt:270,343` -- the existing decode-and-redact pattern for log chunks. Reuse its UTF-8-safe handling.
- `data/.../Repositories.kt:159-214` -- `RoomProjectPort.delete`: add the block inside `withLifecycle` after `markProjectDeleting` (and on resume), then the stop loop before the `deleteOwnedData` loop.
- `data/.../Repositories.kt:282-306` -- `RoomConversationPort.delete` and `deleteOwnedData`: three phases; `forget` after the row is gone.
- `data/.../LumynoidData.kt:43,61` -- constructor wiring; add `processes: () -> BackgroundProcessPort`.
- `app/.../LumynoidApp.kt:63-70,103` -- pass `{ backgroundProcesses }` into `LumynoidData`.
- `app/.../ChatViewModel.kt:56` -- `ChatState`: add the open chat's processes, combined from `graph.backgroundProcesses.processes`. Add `stopProcess(id)` and a log-tail flow that polls only while the list is open. Note: `deleteConversation` (line 694) holds `conversationLock` for the whole delete, so sends wait up to about 5 s while processes stop. That is accepted.
- `app/.../Screens.kt:138-306` -- `ChatScreen`: the strip goes before `StatusRow` (line 288). `Components.kt:300` `LumynoidBottomSheet`.
- `app/src/main/res/values/strings.xml:189-199` -- existing process plurals; add the list strings.
- Tests:
  - `userland/.../BackgroundProcessesTest.kt`: fake guest pattern.
  - `data/.../ProjectDeletionTest.kt`, `PersistenceTest.kt`, `ChatWorkspaceFakes.kt`: delete-path fakes.
  - `app/.../ChatDesignTest.kt`.

## Tasks & Acceptance

**Execution:**
- [x] `core/.../Ports.kt` -- the four port members with KDoc, and Empty no-ops.
- [x] `userland/.../BackgroundProcesses.kt`, `UserlandRuntime.kt` -- the block set, the `reserve` refusal, `forget`, `logTail` and the redaction parameter.
- [x] `data/.../Repositories.kt`, `LumynoidData.kt` -- `stopConversationWork`, the three-phase chat delete and the project delete order, all with unblock on failure.
- [x] `app/.../LumynoidApp.kt` -- the lazy port lambda for `:data`.
- [x] `app/.../ChatViewModel.kt`, `Screens.kt` (or a new `BackgroundProcessList.kt`), `strings.xml` -- state, Stop, log polling, the strip and the sheet.
- [x] Tests:
  - `BackgroundProcessesTest`: a blocked conversation is refused; `forget` drops entries and logs; `logTail` checks ownership, is UTF-8-safe and redacts.
  - `PersistenceTest` / `ProjectDeletionTest` with a recording fake port: phase order; busy, scheduled and busy-at-phase-3 rows; `stopFor` never inside the gate; project order stop → chat data → workspace; resume blocks again.
  - A pure function for the strip label or status text, if one is extracted.

**Acceptance Criteria:**
- Given a chat with a RUNNING process, when the user opens the list and taps Stop, then the status becomes Stopped (user) within the grace period and Stop disappears.
- Given a delete of a chat or project with RUNNING processes, when it succeeds, then no process of those conversations is RUNNING before any workspace or chat file is deleted, and their entries no longer appear in `processes`.
- Given the build, when the unit tests, the 3 debug APK builds and verify-apk run, then they pass.

## Implementation Notes

- Port: `blockStarts`/`unblockStarts` are plain; `forget` and `logTail` are `suspend` (file IO). `logTail` runs on IO and returns null when the log is gone. The block set lives in `BackgroundProcesses`; both delete paths call `unblockStarts` in `finally`, so a block never outlives its delete call (success, busy or failure).
- `:data`: `RoomConversationPort.stopConversationWork(id, reason)` is the one per-conversation function; `RoomProjectPort` calls it through its `conversations` reference. The 11.4 grant revoke is not implemented (comment marks the spot). `forget` runs at the end of `deleteOwnedData`, after the row is gone, so both delete paths get it.
- Plain chat phase 1 uses `withLifecycle` (not `deleteWhenIdle`) to see the pending set; a missing row still counts as already deleted. Phase 3 repeats the scope and schedule checks.
- `processes: () -> BackgroundProcessPort` has a default of the Empty port on `LumynoidData`, `RoomConversationPort` and `RoomProjectPort` so tests and the projectsCheck/androidTest call sites compile; `AppGraph` passes `{ backgroundProcesses }`.
- App: the ViewModel reads the port through a `viewModelScope.async(Dispatchers.IO)` so `UserlandRuntime.create` never runs on main. Log tail is read only for the expanded row, about once a second, and stops when the row or sheet closes. Stop takes no `conversationLock`.
- New `BackgroundProcessList.kt` holds the strip, the sheet and the pure helpers (`processStrip`, `processStatusLabel`, `canStopProcess`).
- Tests added: `BackgroundProcessesTest` (block, forget, logTail), `ConversationProcessCleanupTest` (phase order, gate, busy, scheduled, busy-at-phase-3, failure, project order, resume), `BackgroundProcessListTest`.

## Plan Change Log

## Review Triage Log

Quick lens (Claude subagent), loop 0. Before review, the matrix audit added `processesOf` with a test for the "Other chat" row.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | `ChatViewModel` `state` waits on `processPort.await()`, a failed create crashes | medium | patch | `combine` needs every input once; `chatProcesses` had no seed, so chat state stayed `ChatState()` until `UserlandRuntime.create` returned. Seed empty and catch. |
| 2 | `showProcesses` stays true when the strip vanishes, the sheet reopens by itself | low | reject | Needs the chat's only entries discarded while the sheet is open (a cancelled `shell_process_start`). Rare, and the fix adds a guard. |
| 3 | Strip only drawn when a provider is configured | low | patch | `Screens.kt` drew it inside the `providerConfigured` branch. Moving one line is a direct correction. |
| 4 | Ended process's log opens at the top | medium | patch | `LaunchedEffect(text)` scrolls to a stale `maxValue`. An ended log never changes again, so the last lines stay off-screen. Follow `maxValue` instead. |
| 5 | Project delete stops member chats one after another | low | reject | Costs N × grace only for processes that ignore SIGTERM, at most 5 processes in all. The plan asks for awaited stops, not parallel ones, and parallel stops add concurrency. |
| 6 | `processes()` read on Main in both delete paths | low | patch | Delete callers run on `viewModelScope` (Main). The first read may run `UserlandRuntime.create` and its sweep. `withContext(IO)` is a direct correction. |
| 7 | Log polling continues in the background | low | patch | `collectAsState` ignores the lifecycle. `collectAsStateWithLifecycle` is already a dependency. |

## Design Notes

Why phase 1 runs the checks before blocking: if it stopped first, a chat referenced by a schedule would lose its processes and still not be deleted. The block lives in the registry, not in `TaskRunner`, because a task admitted between phases 1 and 3 is legal. Only its `shell_process_start` must fail, and phase 3 then reports busy.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success.
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.

**Manual checks:**
- Owner phone check at the end of Epic 11 (CI debug APK), as in the ticket's verify:
  - A process the agent started shows in the chat with its status and log.
  - Stop ends it.
  - Deleting a plain chat, a project chat and a project each stops its processes and their children before the files are deleted.

**Result (2026-12-11):** the owner ran these checks on the CI debug APK from run 48708412245 and reported that they pass. No per-check details were recorded.
