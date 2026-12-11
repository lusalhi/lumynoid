---
title: 'Epic 10 design leftovers: Geist date/time pickers and the design field for project instructions'
type: feature
ticket: ''
created: '2026-12-11'
status: built
baseline_revision: 'fce128da05e1df8f8fecf2e1dc86eaeddeeb2b2f'
route: full
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Epic 10 left two screens off the design. The schedule form opens the framework `DatePickerDialog` and `TimePickerDialog`, which use the platform font and look, not Geist. Project instructions is the last plain M3 `OutlinedTextField`. `deferred-work.md` also still lists Epic 10 items that 10.4–10.6 already fixed.

**Approach:** Swap the two framework dialogs for Compose Material 3 date and time pickers in dialogs, coloured from `LumynoidTheme` (Geist comes from the app typography). Move Project instructions onto the shared `OnboardingField`. Close the stale deferred entries.

## Boundaries & Constraints

**Always:**
- The schedule picks the same values as today. ONCE: the date and time change `triggerAtMillis` in the schedule's `zoneId`, with seconds and nanos at 0. DAILY/WEEKLY: time changes `onTimeChange(hour, minute)`. 24-hour mode follows `DateFormat.is24HourFormat(context)`.
- Pickers use design colours in light and dark: `bg` surfaces, `signal`/`onSignal` for the selected day and time, `text`/`text2`/`text3` for labels. Dialog buttons are the app's text-style actions. Labels come from `strings.xml` (English).
- Project instructions keeps its behaviour: the count line, the over-limit and save-failed messages, Save disabled over the limit, the field disabled while saving, and the field filling the free height above the count.
- Owner decision 2026-12-11: keep the design's `borderStrong` for unfocused field borders (no contrast change).
- Owner decision 2026-12-11: a Sonnet subagent builds; omp `openai-codex/gpt-6.2-sol` (high) reviews.
- Owner decision 2026-12-11 (review): the time dialog keeps a dial/keyboard toggle like the old Android dialog: an icon button switches between `TimePicker` and typed hour/minute (`TimeInput`), so exact minutes can be set without dragging.

**Never:**
- No new schedule features: no date range limits beyond today's, no seconds, no time zone picker.
- No change to `OnboardingField`'s existing look for its current callers.
- No new dependency; use the Material 3 already in the Compose BOM.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Pick a date (ONCE) | trigger 2026-12-20 09:30 in Asia/Jakarta, pick 2026-12-25 | trigger 2026-12-25 09:30 Asia/Jakarta | none |
| Date near midnight | zone UTC+14 or UTC−11, picked day | the stored local date equals the day tapped (picker UTC millis converted as a date, not an instant) | none |
| Pick a time (ONCE) | pick 18:05 | same date, 18:05:00 | none |
| Pick a time (DAILY/WEEKLY) | pick 07:00 | `onTimeChange(7, 0)` | none |
| Cancel | dismiss or tap Cancel | value unchanged | none |
| Form disabled | `enabled = false` | the picker fields do not open | none |

</frozen-after-approval>

## Code Map

- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ScheduleScreen.kt` -- `pickDate()`/`pickTime()` (~803–842) build framework dialogs; `PickerField` callers at ~849–890. `defaultOnceTriggerMillis` (~923) is the existing pure helper style.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/Components.kt` -- `OnboardingField` (~563, label above, 1 dp `borderStrong`, `errorText`, `minLines`), `TextAction` (~1039), `PickerField` (~796). Reuse these; do not add a parallel field.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/Theme.kt` -- `LumynoidTheme.colors` (bg, fill, fillStrong, signal, onSignal, text, text2, text3, borderStrong), `lumynoidTypography` is Geist on every slot.
- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ConversationScreens.kt` -- project instructions screen (~710–800), the `OutlinedTextField` at ~762 with `weight(1f)`.
- `app/src/test/kotlin/dev/lusalhi/lumynoid/app/ScheduleSupportTest.kt` -- home for the new pure-helper tests.
- `_bmad-output/initiative-lumynoid/deferred-work.md` -- entries at lines 37–51 (Switch, Geist pickers, border-strong, provider label, fd 3 slot).

## Tasks & Acceptance

**Execution:**
- [ ] `ScheduleScreen.kt` -- replace `pickDate`/`pickTime` with state that shows an M3 `DatePickerDialog` + `DatePicker` and a time dialog + `TimePicker`, coloured from `LumynoidTheme`. Put the date and time math in small `internal` pure functions (picked UTC-midnight millis + zone → new trigger; trigger + hour/minute → new trigger). Drop the `android.app` picker imports.
- [ ] `ConversationScreens.kt` (+ `Components.kt` only if needed) -- use `OnboardingField` for Project instructions with the over-limit or save-failed text as `errorText`. If the box cannot fill the free height, add an optional `fill` flag to `OnboardingField` whose default keeps every current caller unchanged.
- [ ] `ScheduleSupportTest.kt` -- unit-test the helpers against the I/O matrix rows (date in a positive and a negative far offset zone, ONCE time, seconds zeroed).
- [ ] `deferred-work.md` -- add a `resolution:` line to the five Epic 10 entries: Switch off-state and provider label (fixed in 10.4/10.5), fd 3 slot (removed in 10.6, e2eda32, and the worker deleted in 6.12), border-strong (owner kept the design token 2026-12-11), Geist pickers (this plan).

**Acceptance Criteria:**
- Given the schedule form in light or dark mode, when the user opens the date or time field, then the picker shows Geist text and design colours, and confirming updates the field value as before.
- Given Project instructions, when the user types past the limit, then the field border and message turn to the error colour, Save is disabled, and the count stays visible.
- Given any other screen that uses `OnboardingField`, then it looks the same as before.

## Design Notes

M3 `DatePickerState.selectedDateMillis` is UTC midnight of the tapped day. Convert it with `Instant.ofEpochMilli(ms).atZone(ZoneOffset.UTC).toLocalDate()`, then apply that date to the schedule's zoned time. Do not treat it as an instant in `zoneId`, or the day shifts in far-offset zones. Seed the picker the same way: `selectedDateTime.toLocalDate().atStartOfDay(ZoneOffset.UTC)`.

## Verification

**Commands:**
- `./gradlew :app:testDebugUnitTest :app:checkDependencyPolicy` -- expected: pass.
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test` -- expected: pass.
- `./gradlew :app:assembleDebug` then `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/app-debug.apk` -- expected: pass.
- `git grep -nE "android.app.(DatePickerDialog|TimePickerDialog)|OutlinedTextField\(" app/src/main` -- expected: no match.

**Manual checks:**
- Owner phone check, batched with the Epic 10 close check: schedule date and time pickers in light and dark mode (dial, keyboard toggle, landscape), Cancel leaves the value, a daily schedule's time change, Project instructions over the limit and tapping into existing text.

## Implementation Notes

**Build:** Sonnet subagent, 2026-12-11.
- Schedule: M3 `DatePickerDialog` + `DatePicker` (vertical scroll for short windows) and a `Dialog` with `TimePicker`/`TimeInput` behind a dial/keyboard toggle, because this Compose version has no stable time dialog. Colours come from `LumynoidTheme`; buttons are `TextAction`.
- Date math lives in `pickedLocalDate`, `datePickerSeedMillis`, `triggerWithPickedDate` and `triggerWithPickedTime`. In a daylight-saving overlap they keep the old trigger's offset, so confirming an unchanged value changes nothing.
- `OnboardingField` gained `fill: Boolean = false`; Project instructions uses it with the error text as `errorText`.
- New: `ic_lucide_keyboard.xml` and 5 strings. Removed: the framework picker theme hooks and the `values-night/themes.xml` that held only that style.
- The builder also ran its own omp pass before the step-4 review and fixed three things: the DST overlap, a scrollable time dialog, and `signal` on the selected time fields.

**Matrix audit:** unit tests cover the ONCE date and time rows (Jakarta, Kiritimati and Pago_Pago, seconds and millis zeroed, DST overlap). The DAILY/WEEKLY `onTimeChange`, Cancel and disabled-form rows are composable wiring. The app has no Compose UI test harness, and adding one is a new dependency, so these rows go to the owner's phone check.

## Plan Change Log

## Review Triage Log

**Pass 1 (quick, omp gpt-6.2-sol high), 2026-12-11:** 6 findings: 0 high, 2 medium, 4 low, 0 false. 4 patch, 1 patched after an owner decision, 1 defer.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | Editing an ONCE schedule seeds and saves in the device zone, not the stored `zoneId` | medium | defer | `ScheduleScreen.kt` `val zoneId = ZoneId.systemDefault().id` in the edit form is untouched by this diff; the old framework pickers used the same zone. New deferred-work entry. |
| 2 | `fill` tap handler consumes the tap, so tapping into existing instructions text no longer places the cursor | medium | patch | Child `detectTapGestures` consumes the up before the BasicTextField's own handler in the parent. Fix: drop the handler; the field's modifier already covers the box. |
| 3 | Time dialog lost the keyboard entry mode; keyboard/TalkBack set minutes in 5-minute steps | medium | patch (intent gap resolved) | The plan did not settle input mode; the owner chose a dial/keyboard toggle (frozen block). |
| 4 | Date dialog's fixed-height calendar is cut off on short windows | low | patch | No orientation lock in the manifest; one-modifier fix (`verticalScroll`). The year grid has a required height, so nesting is safe. |
| 5 | Tests pass `nano = 5`, dropped by `toEpochMilli()` | low | patch | Use 5 ms so leftover sub-second millis would fail. |
| 6 | Framework picker theme hooks and styles left in `themes.xml` | low | patch | No remaining caller; direct deletion. |
