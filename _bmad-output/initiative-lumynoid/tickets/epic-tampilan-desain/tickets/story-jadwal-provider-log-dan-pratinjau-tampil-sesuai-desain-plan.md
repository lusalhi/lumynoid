---
title: 'Jadwal, provider, log, dan pratinjau tampil sesuai desain'
type: feature
ticket: '5'
created: '2026-12-08'
status: built
baseline_revision: '2b838de3bb7d90736aeb365d2289b691c8fcf7fc'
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

**Problem:** Schedules, phone setup guide, Providers, Action log and the file previews still use stock Material (AlertDialog, Card, TextButton, Switch).

**Approach:** Restyle them to the Wonder pages "Scheduled", "Providers & Quota", Agent → "Action Log Screen"/"Html Preview Screen" and Projects → "Preview Unavailable", reusing the 10.1–10.4 shared components. Every existing feature stays reachable.

## Boundaries & Constraints

**Always:**
- Decision 2026-12-08 (owner): keep these undesigned features, restyled:
  - Schedule project picker (a row in the form), Edit (reuses the form screen as "Edit scheduled task"), Delete (long-press sheet like chats in 10.4).
  - Provider switching and backups: tap row → Edit; long-press row → sheet with Use for chat, Add as backup (model choice), Remove from backup, Move earlier/later, Change backup model. No drag.
  - Text-file preview with Copy file.
- Design parts with no app data or feature are skipped, not built:
  - Action log filter chips.
  - Provider trash icon (no delete-provider feature).
  - Preview file tabs and share icon.
  - Phone guide "I've done this".
  - Schedule last-run meta ("Ran today", "Failed: …").
  - "Drag to reorder" text.
- Existing strings and behavior win over sample text (epic Boundaries). New text goes in English in `strings.xml`. Icon buttons get a `contentDescription`.
- Schedule rules stay unchanged: validation, paused/re-arming, exact-alarm handling, one-time re-enable refusal, project lock on edit, toasts.
- androidTests find elements by text: keep `action_log_title`, `action_log_back`, `preview_copy_file`, `preview_unavailable` resolvable (an icon button keeps its text as `contentDescription`).

**Never:** new dependencies; new features; changes to core/llm/scheduler logic; AD-10 card rules.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error Handling |
|---|---|---|---|
| Phone not ready | any reliability step missing | Schedules banner "N of M phone setup steps left" opens the guide | none missing → no banner |
| Paused schedule | `isPaused` | title text3, switch shows `enabled` (decision 2026-12-08, owner), meta "Paused" / "Paused · Exact alarm needed" | Open settings stays reachable from the banner/guide |
| New/Edit task | invalid prompt/time or archived project | Save disabled or existing error text | existing toasts |
| Backup sheet | provider with no models | Add as backup disabled | save failure shows the existing error |
| Preview blocked | file outside project or deleting | Preview Unavailable layout + Back | — |

</frozen-after-approval>

## Code Map

All app paths under `app/src/main/kotlin/dev/lusalhi/lumynoid/app/`.
- `ScheduleScreen.kt`:
  - `ScheduleScreen` :69, the inline form :152-308, timing fields :530-653, `ScheduledTaskRow` :683, `EditScheduleDialog` :830, `DeleteScheduleDialog` :1009.
  - Split into a list screen plus a full-screen form used for New and Edit (local state or a new `Screen` value). Keep all the ChatViewModel calls.
- `ScheduleOnboarding.kt`: `ScheduleOnboardingDialog` :301 (AlertDialog). It becomes a full-screen `Dialog` "Keep tasks on time" with the same `showScheduleOnboarding` trigger (MainActivity:159-167, LumynoidApp.kt:86-110). Steps:
  - 3 checkable steps (notifications, exact alarms, battery).
  - An autostart step with the brand steps and the existing "Open autostart settings".
  - Progress counts the 3 checkable steps.
- `ProviderScreens.kt`: `ProviderListScreen` :103, `BackupSettings` :168, `BackupModelMenu` :235, `CallLimitSetting` :263, `ProviderFormScreen` :291, `ModelChoices` :413, `TestResult` :435.
  - `FirstRunFlow` (Onboarding.kt) is already done; don't touch it.
  - `ProvidersViewModel.kt`: `use` :360, `chooseBackupModel` :370, `disableBackup` :376, `moveBackup` :380, `saveCallLimit` :133. Logic is unchanged.
  - `ProviderAvailability.kt` :26: restyle with Lumynoid tokens. The active card shows the first `rateLimits`/credits entry as "label remaining / limit" plus a bar when both are known. Keep `providerStatusRes`.
  - `CatalogModel.supportsTools` (core Ports.kt:119) → "Tools"/"Chat only" tag in the model list.
- Call limit stays on the Providers screen as in 10.4 (Settings "Task limit" opens Providers). `CallLimitSetting` is restyled as an undesigned "Task limit" section below the footer: group label, `OnboardingField`, existing errors, small Save pill.
- `ActionLogScreen.kt`: list :48-150, `ActionDetail` :154 (no artboard: shared components only; keep jump top/end), status labels :261-287.
  - Rows: mono time from `TaskEvent.at` (HH:mm), a tool icon (reuse the 10.3 tool icon mapping in ToolCards.kt), title, mono target · exit, approval line.
  - Subtitle: conversation title · N actions.
- `ArtifactHtmlActivity.kt` :42/`HtmlFilePreview` :115 and `ArtifactPreviewScreen.kt` (`ArtifactTextDialog` :79, `PreviewHeader` :98, `TextFilePreview` :112):
  - Close X + "Preview" title + mono subtitle.
  - The WebView sits in a bordered card with radius 14.
  - JavaScript toggle becomes the "Offline preview" bottom card with a switch.
  - Unavailable → Preview Unavailable layout. `PreviewCard` :50 is already done.
- Shared components:
  - Use Components.kt: `LumynoidScreenHeader`, `GroupLabel`, `PrimaryButton`, `SecondaryButton`, `DangerButton`, `LumynoidBottomSheet`, `LumynoidFab`, `LucideIcon`, `LumynoidIconButton`.
  - Move into Components.kt and share: `SettingsRow` (SettingsScreen.kt:129), `DeleteSheet`/`ActionsSheet`/`SheetAction` (ConversationScreens.kt:634-679), `OnboardingField` (Onboarding.kt:682), `SmallPill` (Screens.kt:556).
  - Add `LumynoidSwitch` (44×26 pill; on = signal with onSignal thumb; off = fillStrong with bg thumb) and a segmented control (fill track, bg selected).
- `Screens.kt` `SetupBanner`/`SetupPrompt` :649-668: restyle as the bordered banner card.

## Tasks & Acceptance

**Execution:**
- [ ] `Components.kt` -- move/add the shared pieces above -- one source for rows, sheets, fields, switch.
- [ ] `ScheduleScreen.kt`, `ScheduleOnboarding.kt` -- list + form screen + guide per Design Notes.
- [ ] `ProviderScreens.kt`, `ProviderAvailability.kt` -- providers list, edit/add form, row sheet, Task limit section.
- [ ] `ActionLogScreen.kt`, `ArtifactPreviewScreen.kt`, `ArtifactHtmlActivity.kt` -- log and previews.
- [ ] `strings.xml` -- new strings; remove strings left unused.
- [ ] `app/src/test/.../ScreensDesignTest.kt` -- pure helpers:
  - phone-steps count
  - schedule meta line (next / runs once / paused)
  - action-log time label
  - active-quota pick

**Acceptance Criteria:**
- Given light/dark, the screens match the named artboards except the skipped parts.
- Given any action that existed at baseline on these screens, it is still reachable.
- Given the build, no stock `AlertDialog`/`Card`/`TextButton`/Material `Switch` remains in the touched screens, except the platform date/time pickers.

## Implementation Notes

- 2026-12-08: the owner answered "Langsung kerjakan oleh opus, review sol", taken as Approve and continue. The plan runs about 2300 tokens, over the 1600 target; it is kept whole as in 10.4. The build runs on an Opus subagent, and the review on omp openai-codex/gpt-6.2-sol high.

- Verification 2026-12-08 after review patches: the full unit set, `assembleDebug`, `compileDebugAndroidTestKotlin`, `userland:assembleDebugAndroidTest`, `checkDependencyPolicy`, `compileSkillCheckKotlin`, `compileProjectsCheckKotlin` pass.
- Not run: androidTests (no device), so the Preview-blocked and backup-sheet matrix rows rely on the 10.4–10.5 phone check. Known gaps against the artboards: no Tools tag on the active card (review #7), the skipped parts listed in Boundaries, and existing strings kept over sample text.

## Plan Change Log

## Review Triage Log

Loop 0, quick lens (omp openai-codex/gpt-6.2-sol, high). Verdicts: high 0, medium 1, low 6, false 1, plus 1 that asks the owner. Of these, 2 were patched, 6 rejected, and 1 is waiting on the owner.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | Permission-paused task keeps the switch on; matrix says "switch off" | false | rejected (owner 2026-12-08: switch ON + Paused text; matrix updated) | `isPaused` (Ports.kt:303) covers only `enabled` tasks. A switch shown off for an enabled task would be wrong, and tapping it would re-send `enabled=true`. The matrix row conflicts with the data, so the owner decides. |
| 2 | Guide entry gone from Schedules once 3 steps are done | low | rejected | Still reachable from Settings → Battery and autostart (SettingsScreen). A fix adds a branch. |
| 3 | Deleted project resets the New task form to "No project" | low | rejected | Pre-existing: the baseline had the same reset at ScheduleScreen.kt:106-108 (2b838de). The rare race is unchanged. |
| 4 | Rotating mid-save can resubmit the form | low | rejected | Needs rotation during a sub-second save. A fix needs state hoisting into the ViewModel. |
| 5 | Busy DeleteSheet ignores dismiss after M3 has already hidden it → invisible mounted sheet | medium | patch | Components.kt:484. Material3 hides the sheet before it calls `onDismissRequest`. A delete error then lands unseen. |
| 6 | Active provider also listed under "When it hits a limit" | low | patch | ProviderScreens.kt:176-188. `LlmRouter.routeCandidates` skips the active provider. Direct filter. |
| 7 | Active card lacks the Tools tag | low | rejected | The flag lives in data `ModelProfile`, which `ProvidersState` doesn't expose. Plumbing a new state field for a cosmetic tag; the gap is noted for the phone check. |
| 8 | Show/hide API key eye is a new action | false | rejected | The first-run provider form already had the same eye toggle at baseline (Onboarding.kt:537-541, 2b838de); the field is shared. |
| 10 | After patch 6, Move earlier/later still counts the hidden active entry, so a move can swap with it and look like a no-op | low | rejected | Needs the active provider to also hold a saved backup entry. A press does nothing harmful, and the fix changes ViewModel ordering. |
| 9 | Save/Test feedback can sit off-screen in a short viewport | low | rejected | The layout follows the artboards (fixed bottom actions). A fix adds scroll-to-error logic. |

## Design Notes

Tokens and type scale are the same as 10.4: header back 22, title 28/34 semibold, padding h20; group label 12 caps; rows py14 with bottom border.
- **Schedules list:**
  - Banner: border-strong, radius 14, warning 18, title 14 medium, body 13 text2, chevron.
  - Row: title 16 medium; when line 13 mono text2 (e.g. "Every day · 07:00"); switch on the right; meta 12.5 text3 ("Next: …" / "Runs once" / "Paused").
  - FAB "New task".
- **Form:**
  - Close X; title 28 "New scheduled task".
  - Labels 13 text2.
  - Prompt field with a signal border when focused, radius 14.
  - Repeat segmented control: Once/Daily/Weekly.
  - Weekday circles 40 dp: signal fill when selected, border otherwise.
  - "At" field: clock icon, mono time, zone at the right in text3. Once adds a date field in the same style.
  - Project row.
  - Two info lines (message_square, bell, 13 text2).
  - Full-width Save task.
- **Guide:**
  - Phone line (smartphone 14 + brand).
  - 4 dp progress bar in signal with an "n / m" mono count.
  - Numbered steps: done = signal check circle and struck-through title; current = signal ring.
  - The step action is a Primary pill; brand steps sit in a fill card with numbered lines.
- **Providers:**
  - Header "+ Add" secondary pill, intro 14 text2.
  - "USED FOR CHAT" card with a signal border: 40 dp signal tile with initial, name 17 semibold, mono model, Tools tag, quota row and bar, caption 12 text3.
  - "WHEN IT HITS A LIMIT" + caption; rows with a 32 dp bordered initial tile, name 16 medium, mono model, status 13 (error for key rejected), chevron.
  - Footer info line.
  - Providers that are not active and not backups go in a third group, "Not used". There's no artboard for it, so it uses the same row.
- **Edit:**
  - Title = provider name.
  - Base URL / API key / Model fields, radius 14.
  - Model search field with a result list card (check, mono id, Tools/Chat only tag) and "N models available" caption.
  - Error box: errorSoft, x icon.
  - Bottom row: Test again (secondary) + Save (primary).
  - Add keeps the preset chips and the name field above.
- **Action log:** subtitle 14 text2; rows: time 13 mono text3, icon 18, title 16 medium (error when failed), mono target 13 text3, "✓ You allowed it" 12.5 signalText, chevron.
- **Preview:**
  - Top bar: X, centred "Preview" 17 semibold, mono subtitle 12 text3.
  - Content card: border, radius 14, margin h16.
  - Bottom card: fill, radius 14, shield icon, "Offline preview", body 13 text2, switch.
- **Unavailable:** 56 dp fill tile with file_x, title 18 semibold, body 14 text2 centred, "Back to chat" secondary pill.
- Exact values: Wonder file "Lumynoid — Monochrome + Pink".
  - Page Scheduled `340a1f03-597d-5ae5-8102-6f5d39e313ea`: artboards `exp`, `its`, `sku`.
  - Page Providers `3b28c4f2-8ff7-51a5-adc0-10eddc72364a`: `you`, `gaz`.
  - Page Agent `17e33a6b-03e0-5bb6-b59f-c8c123f478f0`: `fir`, `you`.
  - Page Projects `be730731-4858-5975-82af-b4eb3e0e0e43`: `pay`.

- **Build cautions:**
  - Time: minSdk is 29, so use `Instant.ofEpochMilli(ms).atZone(zone)`. Never use `LocalDate.ofInstant` (API 34); it was 10.4's high-severity bug.
  - Order: shared Components.kt moves and `LumynoidSwitch` first, then `:app:compileDebugKotlin`, then compile again after each screen family.
  - androidTests run by text: `onNodeWithText` does not match `contentDescription`. Grep `app/src/androidTest` for every string you touch (`action_log_title`, `action_log_back`, `preview_copy_file`, `preview_unavailable`, the JavaScript-toggle strings). When a text button becomes an icon, switch that finder to `onNodeWithContentDescription`. Keep `preview_unavailable` as the shown text.
  - Offline preview switch: on = scripts enabled. Keep the current default (off) and state.
  - Schedule form:
    - Edit shows the project as a read-only row (the lock stays).
    - The form's own `BackHandler` closes the form, not Schedules.
    - Form fields use `rememberSaveable`.
  - Provider sheet: "Use for chat" is enabled only when the provider has models, as `use` requires today.
  - Remove a string only when nothing references it, including androidTest, skillCheck and projectsCheck sources.

## Verification

**Commands:**
- `./gradlew :core:test :llm:test :scheduler:testDebugUnitTest :data:testDebugUnitTest :app:testDebugUnitTest :userland:testDebugUnitTest` -- pass.
- `PATCHELF=/tmp/lumynoid-patchelf-7Z5SAE/usr/bin/patchelf ./gradlew :app:assembleDebug :app:compileDebugAndroidTestKotlin :userland:assembleDebugAndroidTest :app:checkDependencyPolicy :app:compileSkillCheckKotlin :app:compileProjectsCheckKotlin` -- pass.

**Manual checks:** 10.4–10.5 phone check (second debug APK).
