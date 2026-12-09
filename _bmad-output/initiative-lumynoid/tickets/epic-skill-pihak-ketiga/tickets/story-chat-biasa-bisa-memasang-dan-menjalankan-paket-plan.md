---
title: 'Story 6.17 — Plain chats can install and run packages in a temporary workspace'
type: feature
ticket: 17
created: '2026-12-09'
status: built
baseline_revision: '494df28cc96da7c728bccdd018e51bd11815b9d5'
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

**Problem:** Package tools are hidden in plain chats today, because `ToolContext` carries only a project `workspaceId`. A skill's scripts can therefore run only inside a project.

**Approach:** Add the typed `WorkspaceScope = Project(workspaceId, projectId) | ChatScratch(conversationId)` from AD-27 to `ToolContext`.
- A plain chat gets its own scratch workspace, created on first use under a separate `filesDir` root.
- The scratch is bound at `/workspace` for the package tools, runtime setup/probe and the file tools. File cards open in preview.
- Deleting the chat deletes its scratch, and orphaned scratch folders are swept at start.
- Packages still go into the one shared environment (AD-28).

## Boundaries & Constraints

**Always:**
- A scratch workspace is addressed only through `ChatScratch(conversationId)`. `ToolContext.workspaceId` and `projectId` stay project-only, so project instructions and schedule scope checks do not change.
- Layout: one tree per chat, `filesDir/chat-workspaces/<conversationId>/`, holding `workspace/` (bound at `/workspace`) and `plans/` (package plan files, never bound).
  - It is never under `workspaces/` (legacy adoption scans that root) or under `package-plans/` (adopted projects use the conversation id as their workspace id).
  - It is never in `cacheDir`.
- The scratch is created on first need, not when the chat is created.
- Plain chats get `shell_runtime_setup`, `shell_runtime_probe`, the three file tools and the five `shell_package_*` tools. The cards are the same as in project chats; the run card says the workspace is this chat's.
- A chat with `legacy_workspace_pending` still resolves to no scope and gets no task, so it never gets a scratch.
- Package plan format becomes 3. The canonical text carries a scope line (`project=<id>`+`workspace=<id>`, or `chat=<conversationId>`).
  - A format-2 plan file fails closed with "plan again". It never crashes and never matches.
  - Install and remove accept a plan only when its scope equals the task's scope.
- Delete: inside `deleteWhenIdle`, the order is blobs, then the scratch tree via a new `:core` port, then the row. Retry-safe. A failed scratch delete keeps the row so the delete can be retried.
- Sweep: main process only, before any task is admitted. List the scratch folders first, then read the live conversation ids, and delete only folders whose id is not live.
- Scheduled runs keep the current rule (plan and install only). A schedule made in a plain chat runs in its result conversation's own scratch (AD-16).
- Deleting a project or a chat never touches the shared package environment.
- Preview of a plain chat's file resolves `ChatScratch` from the conversation's stored scope (AD-18). It reads only an existing scratch and never creates one, and it never takes a workspace id from the caller.

**Decisions (owner, 2026-12-09):**
- Plain chats also get the file tools, and their file cards open in preview.
- The plan stays whole (about 2,200 tokens).

**Never:**
- No pip or npm location choice (6.18). No skill install tool (6.14).
- No Room schema change. Deliberate AD-27 deviation: `task.workspace_id` stays project-only and is null for a scratch. The column is never read back, and a plain chat's scope can be derived from its conversation.
- Do not fall back to the scratch when a project scope is missing, invalid or being deleted (AD-27).
- No change to package approval rules or risk classes.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Run a skill script | Plain chat, `shell_package_run python3 /skills/fixture/scripts/hello.py > /workspace/out.txt`-style run | Card, then output. The file is in `chat-workspaces/<id>/workspace/` | Decline → nothing runs, no scratch created |
| Install a package | Plain chat: plan, then install `jq` | Same cards as a project. `jq` is usable from any chat or project | — |
| Isolation | Chat A writes `a.txt`. Chat B and a project list `/workspace` | Neither sees `a.txt` | — |
| Plan scope binding | A plan made in chat A is installed with its digest from chat B or a project | Refused, "plan again" | No mutation |
| Old plan file | A format-2 `plan.json` is left over from before the update | "plan again" | No crash |
| Delete chat | Delete plain chat A | Scratch tree gone, then the chat. Shared packages stay | Scratch delete fails → row kept, retry works |
| Start sweep | A scratch folder with no live conversation, and one with a live conversation | The orphan is deleted, the live one kept | Sweep errors are ignored |
| File tools + preview | Plain chat: `shell_create_file notes.md`, then open the card | The file is in this chat's scratch, and preview shows it. Another chat's preview cannot reach it | Deleted chat → preview unavailable |
| Old chats | A plain chat from before the update | Opens. First package tool creates its scratch | — |
| Project chat | Existing project chat | Unchanged: project workspace at `/workspace`, plans in `package-plans/<workspaceId>` (format 3) | — |

</frozen-after-approval>

## Code Map

- `core/.../core/Tool.kt`:
  - Add `WorkspaceScope` and `ToolContext.scope: WorkspaceScope?`. Derive `workspaceId` and `projectId` from `Project` only.
  - Replace the boolean `requiresWorkspace` gate with a need of `NONE | PROJECT | ANY` (name is the builder's choice). `ToolRegistry.snapshot` (:146) hides a tool whose need the scope does not meet.
- `core/.../core/TaskRunner.kt:80-95` -- `Plain` becomes `ChatScratch(conversationId)`. :268 still passes the project-only `workspaceId`. :750 is unchanged. :752 `canRunSkillScripts` now holds in plain chats (intended).
- `core/.../core/Ports.kt` -- new port such as `ChatWorkspacePort { delete(conversationId); sweep(liveIds) }`, implemented by `:userland`.
- `data/.../Repositories.kt:278-289` (`RoomConversationPort.delete`) and `LumynoidData.kt:39-55` -- take the port and call delete between `deleteBlobs` and `dao.deleteConversation`. Add a query for live conversation ids for the sweep.
- `userland/.../UserlandRuntime.kt`:
  - Add a scope → host directory resolver, used by `operate` (:93), `startWorkspaceGuest` (:119) and `redactHostPaths` (:164).
  - The setup and probe tools need `ANY`.
  - Add the scratch delete/sweep implementation next to `deleteWorkspace` (:330).
- `userland/.../PackagePlans.kt`:
  - `tools()` (:313-325) accepts either scope.
  - Change plan identity, canonical text and JSON (:93-166), and plan storage (:307, :512, :771, :986) to use the scope's plan directory.
  - Change the binding checks (:621, :857). `FORMAT` goes 2 → 3 (:157).
- `userland/.../PackageRemoval.kt:103-183` -- the same identity change for `RemovalPlan`.
- `userland/.../PackageRun.kt:43-216` -- take the scope. The card field shows project vs this chat (:164). Bind the resolved dir (:203, :216).
- `userland/.../CodingTools.kt:40-135` -- the three tools need `ANY` and use the resolver instead of `workspace.directory(workspaceId)`.
- `userland/.../WorkspacePreview.kt:15-26` -- takes a scope (or an already-resolved existing directory) instead of a bare `workspaceId`. It hardcodes `workspaceRoot(context)` today. A missing scratch → null.
- `app/.../LumynoidApp.kt:296-310` (`resolvePublishedArtifact`) -- `Plain` → `ChatScratch(conversationId)` instead of returning null. Callers: `ArtifactPreviewScreen.kt:88` and `ArtifactHtmlActivity.kt:92`, which run in the `:preview` process.
- `app/.../LumynoidApp.kt` -- wire the port into `:data` and `:userland`. Run the sweep at start next to `adoptLegacyWorkspaces` (`MainActivity.kt:79-81`), after adoption.
- `app/.../ToolCards.kt:651,715`, `res/values/strings.xml:326,329,438,439` -- "all projects" becomes "all chats and projects", plus a "this chat's workspace" string. Also update the tool descriptions in `PackagePlans.kt:470,577,744,812`.
- `docs/context-extensions.md` (or the package docs) -- one paragraph on the plain-chat scratch.
- Tests changed on purpose:
  - `PackagePlansTest.toolsAreOnlyOfferedInProjectChats` (:287), plus the identity and digest tests at :978, :1422 and :1575.
  - `PackageRunTest.theRunToolIsOnlyOfferedInProjectChats…` (:557).
  - `TaskRunnerTest.plainToolSnapshotValidatesHiddenWorkspaceRegistrations` (:152).
  - `UserlandToolsTest` fixture (:52).
  - The `PersistenceTest` delete tests (:417, :441, :615).
  - 6.13's plain-chat index AC: plain chats can now run scripts, so their index mentions them.

## Tasks & Acceptance

**Execution:**
- [ ] Core: scope type, tool need, registry gate, runner context, port.
- [ ] Userland: resolver, scratch tree create/delete/sweep, plan format 3 with scope identity, run card, setup/probe.
- [ ] Data: delete order with the port, query for live ids.
- [ ] App: wiring, start sweep, card strings, preview resolution for plain chats.
- [ ] Tests: every matrix row, plus `ScheduleToolsTest` still green with the scratch scope (a plain-chat schedule still has `projectId == null`).

**Acceptance Criteria:**
- Given a plain chat, when its tool snapshot is built, then it has setup, probe, the three file tools and the five package tools, and the skill index mentions running scripts.
- Given a scheduled run from a plain chat, when tools are built, then only plan and install are offered, against the result conversation's scratch.
- Given a plain chat file card, when the chat is deleted, then preview reports the file as unavailable.
- Given a project chat, when any package or file tool runs, then the behavior equals the 6.13 baseline except for the plan format.

## Design Notes

A per-chat tree that keeps `workspace/` and `plans/` side by side keeps the plan files outside the bind, so a script cannot forge a plan. It also makes delete a single tree removal. A separate root avoids both the legacy adoption scan and the id collision with adopted projects.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: all pass.
- `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: success.
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.

**Manual checks:**
- Owner phone check at the end of Epic 6: run the ticket's verify steps with the 6.13 fixtures.

## Implementation Notes

**Shape.**
- `:core`: `WorkspaceScope` (`Project` / `ChatScratch`) and `WorkspaceNeed` (`NONE` / `PROJECT` / `ANY`) replace `Tool.requiresWorkspace`. `ToolContext(taskId, conversationId, scope)` derives `workspaceId` and `projectId` from `Project` only. `ConversationWorkspace.scope(conversationId)` maps `Plain` to `ChatScratch`. New `ChatWorkspacePort { delete; sweep }`.
- `:userland`: `WorkspaceDirectories` is the only place a scope becomes a path. `files`/`plans` create on first use; `existingFiles`/`existingPlans` never create, so an assessment, a card or a preview never makes a scratch. `ChatWorkspaces` implements the port. `CodingTools`, `PackagePlans`, `PackageRemoval`, `PackageRun`, `UserlandRuntime` and `WorkspacePreview` take the scope.
- `:data`: `RoomConversationPort` deletes blobs, then the scratch tree, then the row. Adds `liveConversationIds()`.
- `:app`: builds the port, runs the sweep, resolves preview from the stored scope, and has the run card's "This chat's workspace" field.

**Deviations.**
- **Sweep placement.** It runs in a new `TaskRunner(beforeAdmission = …)` hook, before crash recovery, not next to `adoptLegacyWorkspaces`. This guarantees it finishes before any task is admitted, including when an alarm starts `AgentService`. It runs in the main process only, and errors are ignored. Its order relative to adoption cannot matter (Review Triage Log #4).
- **"Plan again".** A format-2 or wrong-scope plan takes the existing fail-closed path: `assess` → DENIED, and `execute` → `STALE_PLAN`. There is no new message type (Review Triage Log #2).
- **Removal plan format.** Removal plans went from format 1 to 2 (`lumynoid-package-remove-plan-v2`), so they carry the scope too.
- **AD-27 follow-through.** Artifact events do not store the scope; preview derives it from the conversation's stored membership. A plain chat never changes scope, so this is equivalent. The same holds for `task.workspace_id`, which stays project-only.
- **Strings.** `project_new_help` and `project_delete_body` also say "all chats and projects".

**Known risks.**
- The new on-device coverage (`ProjectLifecycleChecks` plain-chat section, `UserlandChecks`) is compiled but has not run. The owner's phone check is at the end of Epic 6.

## Plan Change Log

## Review Triage Log

Pass 1 — quick lens (omp `openai-codex/gpt-6.2-sol`, high), plus one finding from the orchestrator's diff read. Verdicts: 0 high, 1 medium patched, 2 low patched, 5 low rejected, 3 false.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | Scheduled plain-chat runs get setup, probe and the file tools, not only plan and install | false | reject | The AC and Boundaries ("Scheduled runs keep the current rule (plan and install only)") are about the package tools. Scheduled project runs already get setup, probe and file tools; `PackagePlans.tools(interactive=false)` still drops run and removal. |
| 2 | A format-2 or wrong-scope plan ends the turn as "blocked" (assess DENIED) instead of telling the model to plan again | low | reject | Real: `assess` returns DENIED for any plan it cannot load, so `execute`'s `STALE_PLAN` is unreachable from the runner. It was already the path for an unknown digest before 6.17. It is reached only by a plan pending across the update or a forged file, and fixing it means a new assess branch that shows a card for a plan that does not exist. Fail-closed and no crash hold. |
| 3 | Plan and install do not bind the scratch at `/workspace`, and setup never resolves it | false | reject | Plan and install never bound `/workspace` in project chats either (they use `startGlibcGuest` with only their own binds). "Cards same as project" is the rule; run and probe bind the scratch. |
| 4 | The sweep runs before legacy adoption commits, not after it | false | reject | Order cannot matter. Adoption reads only `workspaces/` and legacy-pending rows. The sweep reads only `chat-workspaces/`, and every row (legacy-pending included) counts as live. |
| 5 | A non-directory `chat-workspaces` root blocks deleting project chats and projects | low | reject | `deleteWorkspaceTree` throws when the root exists but is not a directory. Only on-disk corruption reaches this; the guard would add a branch. A missing root returns early. |
| 6 | `ChatWorkspacePort.delete` throws across a port; the cross-port convention wants a typed result | low | reject | Same shape as the existing `deleteWorkspace` lambda used by project deletion. `ChatViewModel.deleteConversation` catches it and the row stays for a retry. Changing it means a new result type on both delete paths. |
| 7 | Artifact events do not record the scope; preview derives it from membership | low | reject | A plain chat never changes scope (no moving between projects), and a legacy-pending chat runs no tasks, so derivation cannot pick a different workspace. Logged as an AD-27 follow-through in Implementation Notes. |
| 8 | The plain-chat delete confirmation does not say workspace files are deleted | medium | patch | `conversation_delete_body` (strings.xml:128) lists messages, log and outputs, but `deleteOwnedData` now removes the scratch tree too. A user can lose files without warning. |
| 9 | `PackageRunTest` drives `execute()` with a fake guest and no skill copies, so the script and the decline are not exercised through the runner | low | reject | The `/skills` bind is built in the same `buildMap` for both scopes and is covered by 6.13's `installedSkillsAreBoundAtSkillsAsAFreshCopyForEachRun`. Decline handling is the runner's generic path. The device run is owed at the end of Epic 6. |
| 10 | README "Coding in chat" says plain chats have no coding tools and packages are shared by projects only | low | patch | README.md:92 is now wrong. Direct text fix. |
| 11 | (orchestrator) File tool card titles say "a project file" in a plain chat | low | patch | strings.xml:315-317. Direct text fix. |
