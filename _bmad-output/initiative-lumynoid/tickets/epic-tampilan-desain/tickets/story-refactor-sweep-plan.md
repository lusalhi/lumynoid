---
title: 'Refactor sweep'
type: refactor
ticket: '6'
created: '2026-12-08'
status: built
baseline_revision: '6f00ba5d654b597515242231469a9c24d15a169c'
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

**Problem:** After 10.1–10.5, some stock Material widgets remain: the crash banner, the chat and project ⋮ menus, the New project and Rename dialogs, the Web Search screen, and a few TextButtons. The skill runtime also still carries the unused input slot (fd 3 and `hasInput`), which was deferred from 10.4.

**Approach:** Restyle what remains with the shared Lumynoid components, following the Wonder artboards where they exist. Remove the fd 3 slot end to end. Behaviour and text stay the same.

## Boundaries & Constraints

**Always:**
- Owner decisions, 2026-12-08:
  - Restyle the stock widgets. This is a visible change, so the phone check comes afterwards.
  - Both ⋮ menus become the floating menu from Projects → "Delete Project Blocked" (`obi.elm`). The chat menu uses the same style.
  - New project and Rename chat become the bottom sheet from Projects → "New Project Sheet" (`mai.mod`). Rename uses the same sheet with its own title and no helper text.
  - Remove the fd 3 slot completely. The child's fds move down by one. A skill install-and-run phone check follows.
- Every action keeps its current enabled and blocked rules and its callbacks. Existing strings win. New text goes in English in `strings.xml`, and icon-only buttons get a `contentDescription`.
- The skill sandbox stays as strict as now:
  - same fd count checks and read/write modes
  - the guard still closes every inherited fd above the last child fd
  - install mode still closes both broker fds
  - the dup staging must not collide with the destination fds

**Never:**
- No "Rename project" item: the app has no such feature.
- Leave as they are:
  - the framework Date/Time pickers in Schedules
  - the unfocused-border contrast question, which the owner decides on the deferred-work entry
- No new features and no change to the conditions under which crash reports are shown.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Notes |
|---|---|---|---|
| Project menu, delete blocked | project has pending work | Delete row text3, reason (`project_delete_busy`) under it, not clickable | as `obi.oer` |
| Chat menu, no actions | `actionLogEnabled=false` | Action log row text3, not clickable | |
| New project, blank name | name empty/blank | Create disabled | as `NameDialog` now |
| Rename | opens with current title | Save calls `onRename(id, name)` | |
| Skill run | install then run via the isolated worker | same exit and output as before; fds 3/4 hold the npm tree and archive, 5/6 the broker | launcher rejects a wrong count, duplicate fds or wrong modes |
| Offline-check fixture | skillCheck/androidTest fixture | no call to the removed `readInput()` | |

</frozen-after-approval>

## Code Map

**Shared components:** `app/src/main/kotlin/dev/lusalhi/lumynoid/app/Components.kt`
- Reuse: `LumynoidBottomSheet`, `OnboardingField`, `PrimaryButton`, `SecondaryButton`, `SmallPill`, `LumynoidSwitch`, `PickerField`, `LumynoidScreenHeader`, `LucideIcon`.
- `DeleteSheet` is the layout model for the name sheet.

**Screens.kt**
- `ChatMenu` (~423-452): DropdownMenu with New chat and Action log.
- `CrashBanner` (~601-624): an M3 Card with TextButtons. Its caller is `MainActivity.kt:136`, which keeps `statusBarsPadding`.
- `FailureBlock` (~515) is the in-app error card to copy for the crash banner's look.

**ConversationScreens.kt**
- Project ⋮ DropdownMenu (~335-360).
- `NameDialog` (~692-719), used at :256 (New project) and :663 (Rename).
- `InstructionsEditor` :773 uses `OutlinedTextField` with weight(1f). Leave it: it was approved in 10.4.

**Other screens**
- `WebSearchSettings.kt` `WebSearchSettingsScreen` 135-262: a fully stock screen.
  - Keep its state, the BackHandler, the save flow, and the rule that a key is never put in saved state.
- `Onboarding.kt` TextButtons: :478 Save anyway (must stay, story 1.9), :587 and :593 load models.
- `WorkspaceSetupSheet.kt:108`: Not now (DENY).

**Skill runtime: fd layout**

| Fd | Now | After |
|---|---|---|
| 3 | empty input | npm tree |
| 4 | npm tree | archive |
| 5 | archive | broker request (write) |
| 6 | broker request (write) | broker reply |
| 7 | broker reply | — |

The cancel descriptor goes from launcher index 7 to 6.

Files to change:
- `userland/.../skill/IsolatedSkillWorker.kt`:
  - Remove `inputFd` (:75), `Payload.input` (:158), the entry in the `descriptors` list (:103) and `hasInput` (:188).
- `userland/.../skill/SkillDescriptors.kt:29`: `stage` drops the nullable source once no caller passes null.
- `userland/.../skill/SkillRuntimeService.kt`:
  - `BINDER_FD_COUNT` 7 → 6.
  - Launch array (:63): `fds[0], fds[1], fds[1], fds[2]..fds[5]`.
- `tools/skill-runtime/launcher.c`:
  - Enum (:17): `CHILD_FDS=6, BROKER_REPLY_FD=6, CANCEL_FD=6, DESCRIPTOR_COUNT=7`.
  - Validation (:189-191): write mode is now `STDOUT` and index 5; regular files are 3..4.
- `tools/skill-runtime/guard.c:36`: `fd > 7` → `fd > 6`.
- `tools/skill-runtime/bootstrap.cjs`:
  - Broker fds 5/6 (:14-15), `readAndClose(3)` and `(4)` (:141, :151).
  - Remove `hasInput` and `closeSync(3)` (:193-201).
- `app/src/skillTestCommon/.../SkillRuntimeFixture.kt:30`: remove `lumynoid.readInput()`, which already throws since 10.4.

Other files that depend on fd numbers:
- `SkillRuntimeFixture.kt:57`: the run-mode fixture checks `fs.writeSync(3, '!')` fails with EBADF. That still holds, because `readAndClose(3)` closes the npm tree first. Keep it.
- Nothing else in `vfs-tools.cjs`, `SkillIsolationCheck.kt` or `SkillRuntimeUiTest.kt` uses an fd number.
- The `skillCheck` build type (`app/build.gradle.kts:57`, `SkillCheckActivity`) is the on-device sandbox check. It covers broker, offline, network and cancel.

Not to change: `tools/userland/verify-apk.py`. It compares the packaged `bootstrap.cjs` with the source, so it keeps passing.

## Tasks & Acceptance

**Execution:**
- [ ] `Components.kt`: add these components.
  - `LumynoidMenu` and `LumynoidMenuItem` (spec in Design Notes), built on a popup anchored under its button.
  - `NameSheet`: icon, title, optional helper, an `OnboardingField` that takes focus, then Cancel and Confirm. Confirm is disabled when the name is blank.
  - `TextAction`: a text-only button in Geist 15sp medium with a color parameter, 46dp tall.
- [ ] `Screens.kt`:
  - `ChatMenu` uses `LumynoidMenu`: New chat with `ic_lucide_plus`, Action log with `ic_lucide_clock`.
  - Restyle `CrashBanner`.
- [ ] `ConversationScreens.kt`:
  - The project menu uses `LumynoidMenu`: Edit instructions, then a divider, then Delete with its blocked reason.
  - `NameDialog` is replaced by `NameSheet`. New project uses `ic_lucide_folder_plus` and a helper string; Rename uses `ic_lucide_pencil`.
- [ ] `WebSearchSettings.kt`: rebuild with the shared components (Design Notes).
- [ ] `Onboarding.kt` and `WorkspaceSetupSheet.kt`: switch the TextButtons to `TextAction`, keeping colours, enabled state and size.
- [ ] Skill runtime files from the Code Map: the fd layout change in Kotlin, C and JS, plus the fixture fix.
- [ ] Make two commits: the UI restyle first, then the fd removal, so the fd change can be reverted alone.
- [ ] `strings.xml`: add `project_new_help` with the artboard text. Remove strings that end up unused.
- [ ] androidTests:
  - Grep `app/src/androidTest` for every string you touch: `chat_more`, `action_log_title`, `project_more_actions`, `project_delete*`, `web_search_*`, `conversation_rename*`, `project_new`/`project_name`/`project_create`.
  - Keep the finders resolving, and update them only where the node type changed.

**Acceptance Criteria:**
- Given the app in light or dark mode, when you open the project ⋮ menu, the chat ⋮ menu, New project, Rename, the crash banner or Web Search, then no stock Material container, button or switch shows, and the menus and sheet match `obi.elm` and `mai.mod`.
- Given a project with pending work, when the ⋮ menu opens, then Delete is disabled and shows its reason.
- Given an installed local npm skill, when it is installed and run on the phone, then it runs exactly as on 6f00ba5.
- Given the repo, when you grep for `hasInput`, `readInput` or `Selected input`, then nothing is found outside `_bmad-output`.

## Design Notes

**Menu** (`obi.elm`):
- 272dp wide, at the right edge under the ⋮ button.
- Container: bg, 1dp `border`, radius-card (14dp), shadow `0 12 32 -8 rgba(0,0,0,.22)`, vertical padding 6dp.
- Item: 42dp tall, horizontal padding 14dp, 15dp icon, gap 10dp, Geist 15sp normal in `text`.
- Disabled item: text3 for the icon and text, with the reason in 13sp text2 indented 25dp.
- The divider is a 1dp `border` top line, and that section has 10dp vertical padding.
- Dark mode uses the dark tokens.

**Name sheet** (`mai.mod`):
- `LumynoidBottomSheet` content with a gap of 16dp.
- Title row: 20dp icon, gap 10dp, title 20sp semibold.
- Helper: 14sp text2.
- Field: label "Project name", 48dp tall, 12dp radius.
- Actions: Cancel (outlined pill) and Create (signal pill), each 48dp tall and equal width, gap 8dp.

**Crash banner:** the design's error card, as in Chat → "Chat Errors And Notices".
- Container: errorSoft, radius-card, padding 14dp, 20dp horizontal margin.
- 18dp `ic_lucide_triangle_alert` in error colour, title in text (medium), body in 13sp text2.
- `SmallPill` Share and Dismiss.

**Web Search:**
- `LumynoidScreenHeader` with back and the title.
- Intro in text2.
- Primary provider: a `PickerField` (globe icon) that opens a `LumynoidMenu` of the choices.
- Toggle rows: label on the left, `LumynoidSwitch` on the right, and the whole row toggleable.
- `OnboardingField` for the endpoint (Uri keyboard) and for the key (password).
  - The hint line goes below in 13sp text3, or the existing error string when there is one.
- Save failure in error colour, then a full-width `PrimaryButton` for Save.

**Build cautions:**
- androidTests find nodes by text, and `onNodeWithText` does not match a `contentDescription`.
- minSdk is 29.
- A popup menu must close before it calls the action, as the current `menu = false; …` does.

## Verification

**Commands** (env `PATCHELF=/tmp/lumynoid-patchelf-7Z5SAE/usr/bin/patchelf`):
- `node --check tools/skill-runtime/bootstrap.cjs`: no errors expected.
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :data:testDebugUnitTest :app:testDebugUnitTest :userland:testDebugUnitTest`: all expected to pass.
- `./gradlew :app:assembleDebug :app:compileDebugAndroidTestKotlin :userland:assembleDebugAndroidTest :app:checkDependencyPolicy :app:compileSkillCheckKotlin :app:compileProjectsCheckKotlin`: expected to succeed, including the native launcher and guard build.
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/<apk> --skill-jni-dir userland/build/userland/skill-runtime/jni/arm64-v8a` (the CI step at `.github/workflows/ci.yml:66`): expected to pass.
- `./gradlew :app:assembleSkillCheck`: expected to succeed. This APK is for the owner's sandbox check.
- `grep -rn "hasInput\|readInput\|Selected input" --include=*.kt --include=*.cjs --include=*.c app userland tools`: expected to find nothing.

**Manual checks:**
- Owner phone check, light and dark mode: both ⋮ menus, New project, Rename, Web Search, and the crash banner (force a crash or seed a report).
- Install the skillCheck APK and open "skill checks": every check should pass. Then install one local npm skill in the debug app and run it.

## Implementation Notes

**Build:** Opus subagent, 2026-12-08. Two local commits:
- 41a2ed3: UI restyle.
- e2eda32: fd slot removal.

**Verified:**
- Every command in Verification was re-run on the orchestrator side and passed: unit tests, the build list, `verify-apk.py`, `assembleSkillCheck`, and the grep.

**Device run** (redroid arm64, Android 14, done by the builder):
- Light and dark mode on: both ⋮ menus, New project and Rename sheets, Web Search, the seeded crash banner, and the onboarding Save anyway and Load models buttons.
- skillCheck APK: 3/3 checks pass (install and approval, file isolation and stop, internet per run).
- Passing: the `WebSourceConfirmationTest` settings tests, and the `SkillRuntimeUiTest` worker isolation, network and financial tests.

**Failures that also occur on 6f00ba5:**
- `ProjectDeletionTest`: a shared-storage marker is missing.
- `WebSourceConfirmationTest.automaticKeyless…`.
- `SkillRuntimeUiTest.localPackageInstallsOnlyAfterAppCardApproval`: flaky.
- `PreviewNavigationTest`: waits for a stale "Log" label.

**Matrix coverage:** the matrix rows are UI and on-device behaviour, so the device run covers them. "Delete blocked" was not seeded on the device; the code passes `canDelete` and the busy reason into the item.

**Not done:**
- `strings.xml` `tool_field_skill_input_hash` ("Selected input SHA-256") remains. It labels old event-log fields, and 10.4 kept it on purpose. The plan's grep covers only kt, cjs and c, and finds nothing.

**Review patches:** 357852a, with 4 fixes from the sol review. The full Verification list was re-run after it and passed, on 2026-12-08.

## Plan Change Log

## Review Triage Log

Loop 0, quick lens (omp openai-codex/gpt-6.2-sol, high): high 0, medium 1, low 3, false 2. Result: 4 patched, 2 rejected.

| # | Finding | Verdict | Route | Evidence |
|---|---|---|---|---|
| 1 | Repo-wide grep still finds "Selected input" (`tool_field_skill_input_hash`) | false | rejected | This is the label for the legacy `skillInputSha256` field in old event logs (`ToolCards.kt:640`), and 10.4 kept it on purpose. Removing it would change how old logs display. The fix would edit this plan's acceptance wording, which the review rules don't allow. The plan's kt/cjs/c grep finds nothing. |
| 2 | Web Search menu (7 rows, about 334 dp) cannot scroll in a short window | medium | patch | The card's Column has no scroll state, and a Popup is bounded to the window. The old DropdownMenu scrolled. Fix: make the Column scrollable. |
| 3 | A tap on the shadow padding inside the Popup does not dismiss | low | patch | The padding sits inside the focusable popup window, so the outside-tap handler never sees the tap. Tapping just below a menu is a common way to close it. Fix: the padding area calls onDismiss. |
| 4 | Shadow is not the exact CSS spec; a divider row skips the 42 dp height | false | rejected | `obi.oer` (the Delete section) is `py-2.5` with no fixed height, so wrap-content with 10 dp padding is the design. A CSS spread shadow has no Compose equivalent, and `shadow(16.dp)` with the 22% colour is the approximation. |
| 5 | The switch pill is a second keyboard focus stop | low | patch | `LumynoidSwitch` is `toggleable` itself (Components.kt:659), and the row is also toggleable. `clearAndSetSemantics` does not remove focus. Fix: one modifier, `canFocus = false`. |
| 6 | Invalid fields lose their error semantics | low | patch | `OnboardingField` only draws the error. The old `OutlinedTextField(isError)` announced it. Fix: add `error()` semantics when `errorText` is set. |
