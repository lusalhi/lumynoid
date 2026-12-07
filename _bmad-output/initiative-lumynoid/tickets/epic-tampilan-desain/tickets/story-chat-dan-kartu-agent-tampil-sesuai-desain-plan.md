---
title: 'Chat dan kartu agent tampil sesuai desain'
type: feature
ticket: '3'
created: '2026-12-07'
status: built
baseline_revision: '6e681c663def62fc9daaadcd02376118ef25aa5f'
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

**Problem:** The chat screen still uses stock Material: text buttons in the top bar, tinted bubbles, M3 cards for tool calls and approvals, and an AlertDialog for links. It does not match the Wonder Chat, Agent, Web and Schedule Approval artboards.

**Approach:** Restyle the chat screen and its rows with the 10.1 tokens and components, light and dark. Behaviour, data and existing strings stay the same. Artboard elements that need data or behaviour the app lacks are skipped.

## Boundaries & Constraints

**Always:**
- Existing strings win over artboard sample text. Keep `approval_approve`/`approval_deny`, `approval_required` (uppercase styling is fine), `link_open`/`link_cancel`, `error_*`, `task_cancelled`, `chat_input_hint`.
- New text goes in English in `strings.xml`. Every icon button has a `contentDescription` from strings.
- Card titles come only from `toolTitle()` (AD-10, C9).
- Approval fields are never cut: no `maxLines` or ellipsis. Summary fields stay on the face; every other arg, plus `shell_replace_file` new content, stays in the details, and the details still open on resolved cards.
- The link dialog shows the full URL, selectable and scrollable (AD-9), and keeps the `openableUri` gating and both error texts.
- Every current chat action stays reachable. The top bar is menu → Conversations on the left and an overflow menu on the right: New chat, Action log (disabled without a conversation), then today's settings and skill items unchanged.
- With no provider, `SetupPrompt` and `SetupBanner` stay (R1).
- Composer keeps the `sending` guard, clears only when accepted and unchanged, keeps `maxLines` 5, IME padding, and the skill-input row.
- No missing evidence ever shows as success.
- Decision 2026-12-07 (owner): build the Workspace Setup Sheet. A pending `runtime_setup` or `glibc_setup` approval in the open chat also opens a bottom sheet once per approval id. Its parts:
  - Title, body and true facts only: download size from `sizeBytes`, runs only while a task needs it, checked against a fingerprint built into the app. There is no network claim and no installed-size figure.
  - A "Show details" expander with the full call.
  - "Download %1$s" = Approve. "Not now" = Decline.
  - Dismissing it by swipe or back only hides it, and the card stays pending in chat.

**Never:**
- New dependencies.
- Changes to `ChatViewModel`, `chatRows` semantics or `actionLogRows`.
- None of these artboard items:
  - step-group headers or step counts
  - "N actions", the elapsed timer, the expiry countdown, decision timestamps, the budget meter
  - "Keep going", "Change model" and "Change limit" buttons
  - the provider·model caption
  - empty-state suggestion rows
  - the code-block Copy button
  - citation badges and the sources list
  - the streaming caret

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Running call | Activity, no outcome, its task is `runningTaskId` | action row with spinner | — |
| Orphan call | Activity, no outcome, task not running | plain row + `tool_no_result` | never success |
| Failed call | `succeeded == false` or exit ≠ 0 | error-soft row, error icon/label | — |
| Pending approval | `canDecide` true | approval card, Decline (secondary) + Approve (primary) | `approval_save_failed` toast as today |
| Resolved approval | approved / denied / expired / cancelled / inactive | one-row summary with status icon; tap opens full fields | — |
| Task failed | any `FailureReason` | notice with icon by reason; Web Search button kept for `WEB_SEARCH_EXHAUSTED` | — |
| Setup approval | pending `runtime_setup`/`glibc_setup` | sheet opens once; Download approves, Not now declines | swipe/back hides sheet, card still decides |
| Link tap | any URL in markdown | bottom sheet with domain, full scrollable URL, Cancel / Open | unopenable → `link_cannot_open`, no Open |

</frozen-after-approval>

## Code Map

- `app/.../app/Screens.kt` -- `ChatScreen` (top bar rows 127-151, list 165-186, composer 190-232), `ChatSettingsMenu` 237, `EventRow` 362, `Bubble` 397. `SetupPrompt`/`SetupBanner` (468-488) are also used by ConversationScreens and ScheduleScreen. Leave them untouched; they change in 10.4/10.5.
- `app/.../app/ToolCards.kt` -- `ActivityCard` 226, `ApprovalCard` 266, `ToolDetails` 336, `CallField`/`ToolText`. `ScheduleSummaryBlock` and `ToolField` are shared with ActionLogScreen.
- `app/.../app/ChatRows.kt` -- `ChatRow.Activity` has no taskId. Add `taskId` from `ToolCallRequested.taskId` (field only).
- `app/.../app/MarkdownBubble.kt` -- `AssistantMarkdown`, `CodeBlock` 175, `LinkDialog` 193.
- `app/.../app/ArtifactPreviewScreen.kt:43` -- `PreviewCard`, shared with ActionLogScreen 221.
- `app/.../app/Components.kt`, `Theme.kt` -- `PrimaryButton`, `SecondaryButton`, `LumynoidTopBar`, `LumynoidCard(Approval)`, `LumynoidIconButton`, `LucideIcon`, `LumynoidTheme.colors/mono`. Lucide drawables available: menu, ellipsis_vertical, arrow_up, square, loader_circle, check, ban, clock, x, octagon_x, circle_alert, gauge, key_round, shuffle, info, folder, external_link, eye, file_plus, file_text, package, search, square_terminal, globe, calendar_clock, chevron_down/up, terminal, wrench, puzzle, trash_2.
- Tests to keep green: `ToolCardsTest`, `MarkdownSafetyTest`, `ActionLogTest`, `ScheduleSupportTest`, `LinkPolicyTest`, `ThemeTest`.

## Tasks & Acceptance

**Execution:**
- [x] `app/.../app/Screens.kt` -- New top bar (menu, title + optional project crumb, overflow). Assistant text plain on bg; user bubble. Notices via `EventRow`. Status row above the composer. Pill composer with 36 dp send/stop. Empty state with a greeting while a provider exists. Per Design Notes.
- [x] `app/.../app/ToolCards.kt` -- Activity action row with pure `activityStatus(row, runningTaskId)` and `toolIcon(key)`. Restyled approval card with resolved one-row state. Field group styling. Pure `failureIcon(reason)` (here or in Screens.kt).
- [x] `app/.../app/WorkspaceSetupSheet.kt` -- new: `WorkspaceSetupSheet(row, onDecision, onDismiss)` per Design Notes; pure `setupSheetApproval(rows, deadlines, now, shownIds)` picks the first pending setup approval not yet shown. `ChatScreen` keeps shown ids in `rememberSaveable`.
- [x] `app/.../app/ChatRows.kt` -- add `taskId` to `ChatRow.Activity`.
- [x] `app/.../app/MarkdownBubble.kt` -- link colour text with underline; inline code and code block per Design Notes; `LinkDialog` becomes a `ModalBottomSheet`.
- [x] `app/.../app/ArtifactPreviewScreen.kt` -- `PreviewCard` as the bordered preview row.
- [x] `app/src/main/res/values/strings.xml` -- new strings: greeting, menu labels, content descriptions, status texts, link helper, "See action log", "exit %1$d".
- [x] `app/src/test/.../ChatDesignTest.kt` -- `toolIcon` non-default for every `toolTitle` key; `failureIcon` covers every `FailureReason`; `activityStatus` for running/orphan/failed/succeeded/unconfirmed; C9 guard that face plus details shows every arg for each approval kind (refactor field selection into a pure function if needed); `statusLine(state)` cases; `setupSheetApproval` (only setup keys, only pending, not shown twice).

**Acceptance Criteria:**
- Given light and dark mode, when the chat shows messages, cards, notices and the composer, then they follow the artboards' layout, type, colours and icons with dark tokens; the stop icon uses `onSignal`.
- Given the old chat menu, when the overflow menu is opened, then every former action is there and works.
- Given a pending approval, when Approve or Decline is tapped, then the decision is recorded as before and the resolved card still opens the full call.

## Implementation Notes

- Beyond the task list:
  - `CardFields.kt` holds the field group and `approvalFieldSplit`, the C9 split.
  - `LumynoidBottomSheet` in `Components.kt` is shared by the link and setup sheets.
  - `LumynoidTopBar` gained an optional `titleContent`.
  - The shown setup-sheet ids live in `MainActivity` above the screen switch (review #1).
  - The androidTests open the overflow menu (`chat_more`) for New chat, Action log and the settings items. They match the uppercase approval label and await both the label and the value of each chat-card field.
  - `chat_new`, `chat_action_log` and `chat_settings_menu` are removed.
- Matrix coverage in `ChatDesignTest`:
  - Running, orphan and failed call: `activityStatusNeverShowsMissingEvidenceAsSuccess`.
  - Pending and resolved approval: `approvalStatusFollowsTheRecordAndTheClock`, `approvalFaceAndDetailsTogetherShowEveryArgumentOfEveryKind`, `scheduleApprovalFieldsAreSummarisedOrKept`.
  - Task failed: `everyFailureReasonHasAnIconAndOnlyGaugeAndKeyReadInTextColour`.
  - Setup approval: `setupSheetOffersOnlyAPendingSetupApprovalOnce`, `setupSizeIsNeverInvented`.
  - Link tap: `LinkPolicyTest` (openable gating).
  - The Approve/Decline taps are covered by the instrumented skill and web tests, which compile but were not run on a device.
- Final verification 2026-12-07 after review patches:
  - `:app:testDebugUnitTest :core:test` passed, with ChatDesignTest 11/11.
  - `:app:compileDebugAndroidTestKotlin` passed.
  - `:app:assembleDebug` passed.
  - `checkDependencyPolicy` passed (183 modules).
  - No visual check was done; light/dark against the artboards is owed to the batched 10.1–10.3 phone check.

## Plan Change Log

## Review Triage Log

Loop 0 — quick lens (Claude subagent; owner asked for no omp): high 0, medium 3, low 4, false 1; 7 patched, 2 rejected.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | Setup sheet reopens after leaving chat | medium | patch | `shownSheets` is saveable inside the CHAT branch of `MainActivity.kt:191`; going to Conversations drops the branch's state holder. Hoisted the id list above `when (state.screen)`. |
| 2 | Resolved approval loses its risk text | medium | patch | The risk line renders only while PENDING; the old card showed `tool_field_risk` in the details on every state. Added to the resolved expansion. |
| 3 | Schedule task text not selectable | low | patch | `FieldGroup` wraps only `maxHeight` values in `SelectionContainer`; the old `ScheduleSummaryBlock` prompt was selectable. |
| 4 | Markdown links render bold | low | patch | Only the annotator/image path gets `linkStyle`; the library default `textLink` is bold + underline. |
| 5 | Icon test checks one direction only | low | rejected | A hand-kept `TOOL_CARD_KEYS` list; tying it to `toolTitle` needs a restructure of `toolTitle` for a rare miss with a visible wrench fallback. |
| 6 | androidTest value-only awaits can match the Activity row | medium | patch | `actionTarget` falls back to `destination`, so the bare value appears in the row too. Tests also await the field label, which only the card renders. |
| 7 | `field()` helper unused in SkillInstallationUiTest | false | rejected | Still called at `SkillInstallationUiTest.kt:237-240` (Action Log assertions). |
| 8 | `chat_new`, `chat_action_log`, `chat_settings_menu` unreferenced | low | patch | No references left in main, test or androidTest; deleted. |
| 9 | Preview row cuts the path and drops media type | low | patch | `maxLines = 1` cut long paths in chat and the action log; path now wraps. Media type dropped by design (row reads "Offline preview · path"). |

## Design Notes

Spacing: list padding h20 v14, item gap 14. Radii: card 14, rows 10, code 12, bubble 18.

- **Top bar:** `LumynoidTopBar` with a 22 dp menu icon (`chat_conversations`) and a 20 dp ellipsis-vertical (`chat_more`).
  - The title is 17 sp semibold. With a project, the title is 15 sp, with a crumb below: folder 12 + project name, 12 sp, text2.
- **User bubble:** fill, radius 18, padding h14 v10, 16 sp, max about 280 dp.
- **Assistant:** plain text on bg, full width, 16/24.
- **Markdown:**
  - Link: text colour, underlined.
  - Inline code: mono 14, fill.
  - Code block: fill, radius 12. A header (language 12 sp medium text3 + bottom border) shows only when a language is set. Body h12 v10, mono 12.5/19.
- **Action row:** fill, radius 10, padding h10 v7, gap 8. Icon 14 text2, `toolTitle` 13 sp text2, target mono 12.5 text3 on one line (only the target may be ellipsised; the full value is in the details). Chevron 16 text3 toggles the details.
  - Running: no fill, 1 dp borderStrong, spinning loader_circle 14, label text medium.
  - Failed: errorSoft, x icon + label in error, "exit N" 12 sp error on the right when the exit code is not 0.
  - Schedule summary and `tool_no_artifact` sit under the row in the expanded column.
- **Preview row:** 1 dp borderStrong, radius 10, eye 14 + `preview_open` · filename 13 sp medium, then "Open" underlined.
- **Approval card:** `LumynoidCard(Approval)`, gap 12.
  - Label row: 8 dp signal dot + `approval_required` uppercase 12 sp semibold, tracking 0.72, signalText; a risk icon 13 on the right.
  - Title: `toolTitle` 17 sp semibold. Risk string below it, 14 sp text2.
  - Field group: bg, 1 dp border, radius 10, rows h12 v10 split by border. Label 12 sp medium text3, value mono 13 text (full, scrollable where today's code scrolls). For `url`, a domain line (14 semibold) goes above the full URL.
  - Details below the field group.
  - Buttons: equal width, 44 dp, Decline `SecondaryButton` left, Approve `PrimaryButton` right.
  - Resolved: border 1 dp, radius 10, padding h10 v8.
    - Icon: check signalText (approved), ban (denied), clock text2 (expired), x text3 (cancelled/inactive).
    - Label 13 sp medium + `toolTitle` 13 sp text3; tap expands the fields and details.
- **Notices:**
  - Failure block: 1 dp borderStrong, radius 14, padding 14. `failureIcon` 18 in error (gauge and key_round in text) + message 14/20 text. Buttons are 38 dp small pills: Web Search settings (when it applies) and "See action log".
  - `INTERRUPTED`: compact row (border, radius 10, circle_alert 14 + 13 sp text2).
  - Cancelled: a filled 11 dp text3 square + `task_cancelled` 12 sp text3.
  - Provider switch / text-only fallback: centred row, shuffle / info 13 + 12 sp text3.
- **Status row** (above the composer, while `runningTaskId` is set):
  - A pending approval for that task: 7 dp signal dot + "Waiting for you", signalText.
  - Otherwise: spinner 13 + "Working…", text2.
- **Composer:** padding h12 t6 b12. Field radius 22, 1 dp borderStrong. Light uses bg with a soft shadow; dark uses fill with no shadow. Padding l16 r6 v6, 16 sp, placeholder text3.
  - Send: 36 dp circle, signal, arrow_up 18 onSignal; disabled is fillStrong/text3.
  - Stop: signal circle with a 13 dp rounded square in onSignal.
- **Empty (provider set):** bottom-aligned "What should we work on?" (30/36 semibold) + `chat_empty` 15 sp text2.
- **Link sheet:** bg, top radius 24, h20, handle.
  - Title row: external_link 20 + `link_dialog_title` 20 sp semibold.
  - URL box: fill, radius 12, domain 14 semibold + full URL mono 13 text2, `heightIn(max = 240.dp)` + vertical scroll + selection.
  - Helper: "Check the address first. It opens in your browser, outside Lumynoid."
  - Buttons: Cancel secondary / Open primary, 48 dp, equal width.

- **Setup sheet:** same sheet shell as the link sheet, padding t10 b30, gap 18.
  - Title "Set up the workspace once" 22/28 semibold, tracking −0.22. Body 15/22 text2: "To run commands and build things, Lumynoid needs a small Linux system on this phone. It downloads once, and you never see a terminal."
  - Fact list: top border, rows v11 gap 12 with bottom border, icon 17 text + 14/20 text.
    - hard_drive_download: "About %1$s to download" (`Formatter.formatShortFileSize`).
    - moon: "Runs only while a task needs it".
    - lock: "Checked against a fingerprint built into the app".
  - "Show details" expander with the card's fields.
  - Buttons: full-width 52 dp `PrimaryButton` "Download %1$s", then a 46 dp text button "Not now", 15 sp medium text. `busy` is not needed: the card's existing decision path is reused.

## Verification

**Commands:**
- `./gradlew :app:testDebugUnitTest :core:test` -- expected: pass, including ChatDesignTest and the tests in the Code Map.
- `PATCHELF=/tmp/lumynoid-patchelf-7Z5SAE/usr/bin/patchelf ./gradlew :app:assembleDebug :app:checkDependencyPolicy` -- expected: BUILD SUCCESSFUL, policy OK.

**Manual checks (batched phone checkpoint for 10.1–10.3, debug APK):**
- Launcher icon, and a wallpaper change leaves the colours unchanged.
- Fresh install → three onboarding screens → first answer. Also a custom URL, Save anyway, and TalkBack on the key fields.
- Chat in light and dark against Chat, Agent, Web and Schedule Approval In Chat. Approve one action and decline one; each card shows the full call. Open a link. Every overflow-menu item works.
