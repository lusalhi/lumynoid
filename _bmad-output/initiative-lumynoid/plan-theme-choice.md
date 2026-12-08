---
title: 'Theme choice: System, Light or Dark, in onboarding and Settings'
type: feature
ticket: ''
created: '2026-12-08'
status: built
baseline_revision: '6b65c0602e1c6d9395273a6a59385a8f922c0d94'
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

**Problem:** The app always follows the phone's light/dark setting. The owner wants to choose System, Light or Dark (request 2026-12-08), on the first-run Welcome screen and in Settings. This supersedes the Epic 10 line that left the Settings "Appearance" row unbuilt.

**Approach:** Save one app-wide theme mode (default System). Apply it to every app screen, the system bars and the framework pickers by overriding the activity's night mode. Settings gets the designed "Appearance" row, which opens a bottom sheet. Welcome gets a 3-segment control above Get started.

## Boundaries & Constraints

**Owner decisions (2026-12-08):**
- Settings → Appearance opens a bottom sheet in the NameSheet style:
  - an "Appearance" title
  - three rows: System, Light and Dark, each with an icon
  - a check on the active row
  - tapping a row applies it and closes the sheet
- Onboarding: a small 3-segment control (System | Light | Dark) on the Welcome screen, above the Get started button. It adds no step.

**Always:**
- Default is System, for new installs and for existing users.
- A choice applies at once, survives an app restart, and the two places always show the same value.
- The Light and Dark choices win over the phone setting everywhere the app draws:
  - Compose screens
  - status and navigation bar icons and colours (`values-night` resources)
  - the schedule date/time pickers
  - the HTML preview activity in the `:preview` process
- System keeps following live phone changes.
- Use the existing Lumynoid tokens and components.

**Never:**
- No wallpaper or dynamic colours.
- No AppCompat or any other new dependency (`checkDependencyPolicy`).
- No other new Settings rows (Crash reports stays unbuilt).
- No change to the onboarding step count or its labels.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Fresh install | No saved mode | System; the Welcome control shows System | Unknown/corrupt saved value reads as System |
| Pick Dark, phone light | Tap Dark | Dark everywhere at once, including the bar icons; saved | No error expected |
| Pick Light, phone dark | Tap Light | Light everywhere; a picker dialog opened from Schedule is light | No error expected |
| System, phone flips | Phone dark mode toggled | App follows | No error expected |
| Light, phone flips | Phone dark mode toggled | Stays light | No error expected |
| Restart | Kill and reopen | Last choice applied before the first frame (no flash of the other theme) | No error expected |
| Preview process alive | Change mode, then open an HTML preview | The preview uses the new mode | Must not read a stale in-process cache |
| Mid-onboarding | Change mode on Welcome | Stays on Welcome; form state kept | No error expected |

</frozen-after-approval>

## Code Map

- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/Theme.kt:218-230`:
  - `LumynoidTheme` picks tokens with `isSystemInDarkTheme()`.
  - Expose whether the theme is dark, for example as `LumynoidTheme.isDark` through a CompositionLocal, so callers stop reading the system flag.
- `Screens.kt:340`: the Composer calls `isSystemInDarkTheme()`. Switch it to the theme's dark flag.
- `MainActivity.kt:39-55` and `ArtifactHtmlActivity.kt` (`:preview` process, internet-denied) are the only activities that call `LumynoidTheme`. Both need the override. The debug-only check activities do not.
- `res/values{,-night}/themes.xml`, `bools.xml` and `colors.xml`:
  - System-bar colours and icons, and `Theme.Lumynoid.PickerDialog`, already resolve per night qualifier.
  - An activity-level uiMode override therefore fixes them with no XML change.
- `LumynoidApp.kt:71,88`: existing `getSharedPreferences` stores. There is no theme store yet.
- `SettingsScreen.kt`:
  - `SettingsInfo` and `SettingsScreen(...)` callbacks, wired at `MainActivity.kt` about line 320.
  - Add the Appearance row last in the "On this phone" group, after Battery. Design: Wonder "App Settings Screen", row `bac.fod`: sun icon, title "Appearance", detail "Follows your system theme", chevron.
  - When Light or Dark is set, the detail reads "Light" or "Dark".
- `Components.kt`:
  - Reuse `LumynoidBottomSheet` (279), and use `NameSheet` as the style reference for the sheet.
  - Reuse `SettingsRow` (410) and `SmallPill` (618).
  - No segmented control exists yet. Build a small one from the tokens: fill-coloured track; the selected segment has a bg surface and text colour; the others use text2. Give it radio-group semantics.
- `Onboarding.kt:223-273` `WelcomeScreen`: put the control in the `bottom` slot above `PrimaryButton`. The `FirstRunFlow` step is `rememberSaveable`, so it survives `recreate()`.
- `res/drawable`:
  - `ic_lucide_moon` and `ic_lucide_smartphone` exist.
  - Add `ic_lucide_sun` (Lucide "sun", same vector format as `ic_lucide_moon.xml`).
- `res/values/strings.xml`: add strings for the Appearance title, the three options, and the "Follows your system theme" detail.

## Tasks & Acceptance

**Execution:**
- [x] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/ThemeMode.kt` (new): `enum ThemeMode { SYSTEM, LIGHT, DARK }`.
  - Add a store that reads from disk on every call, so `:preview` never sees a stale value. A small file under `noBackupFilesDir`, or `SharedPreferences` reopened safely, both work.
  - Add a pure `nightModeFor(mode, systemUiMode)` mapping and an activity helper that applies it as an override configuration in `attachBaseContext` (no override for SYSTEM).
  - Add a setter that saves the mode and then calls `recreate()`.
- [x] `ThemeMode.kt`: on API 31+ also call `UiModeManager.setApplicationNightMode` (MODE_NIGHT_AUTO/NO/YES) on change, and once at app start if it disagrees with the store. The system then recreates activities itself, so do not also call `recreate()` there. API 29–30 keep the attachBaseContext override plus `recreate()`.
- [x] `MainActivity.kt` and `ArtifactHtmlActivity.kt`: apply the override in `attachBaseContext`. Wire the Settings sheet and the Welcome control to the store. A theme recreate must be harmless:
  - `openApprovalNotification()`/`openResultNotification()` in `onCreate` must not reopen a card (guard with `savedInstanceState == null` if they are not one-shot).
  - `onStart` work (`adoptLegacyWorkspaces`, `removeLegacyRootfs`, `reconcileSchedulesInBackground`, `connectAgent`) is safe to repeat, and a running task keeps its cards.
  - The notification-permission prompt (`MainActivity.kt:95-116`) does not fire again.
- [x] `Theme.kt` and `Screens.kt`: add the dark flag from the resolved configuration and drop the direct `isSystemInDarkTheme()` uses.
- [x] `SettingsScreen.kt` and `Components.kt`: add the Appearance row, the appearance bottom sheet and the segmented control.
- [x] `Onboarding.kt`: add the Welcome control. `FirstRunFlow` gets the current mode and an `onThemeMode` callback.
- [x] `res/drawable/ic_lucide_sun.xml` and `res/values/strings.xml`: add the new icon and strings.
- [x] Unit test (`app/src/test`): cover `nightModeFor`, and the store's default, round-trip and unknown values.
- [x] androidTest: in Settings, tap Appearance, pick Dark, `waitForIdle` after the recreate, and check that the row detail reads "Dark". An `@After` resets the store (and the API 31+ app night mode) to System so later tests are not dark. On Welcome, the segments exist and System is selected by default. Adjust any existing test that counts Settings rows or Welcome nodes.

**Acceptance Criteria:**
- Given a fresh install, when Welcome opens, then the System segment is selected and the app matches the phone setting.
- Given the phone is in light mode, when the user picks Dark in Settings, then the screen, the status bar and the navigation bar are dark at once, and the Appearance detail reads "Dark".
- Given Dark was picked, when the app is killed and reopened, then the first frame is dark and Welcome or Settings shows Dark.
- Given Light is picked and the phone is dark, when a schedule date picker or an HTML preview opens, then it is light.
- Given TalkBack, when focus lands on the Welcome control, then each segment reads as one option of a group with its selected state.

## Design Notes

AppCompat's `setDefaultNightMode` uses the same mechanism as this plan, without the dependency:

```kotlin
override fun attachBaseContext(base: Context) {
    super.attachBaseContext(base)
    ThemeModeStore(base).read().nightFlag()?.let { night ->
        applyOverrideConfiguration(Configuration().apply { uiMode = (base.resources.configuration.uiMode and UI_MODE_NIGHT_MASK.inv()) or night })
    }
}
```

Cold start: the system draws the starting window from the manifest theme and the phone's night mode before app code runs. On API 31+ `setApplicationNightMode` covers it (and every process, incl. `:preview`). On API 29–30 the starting window may briefly show the phone's mode; the first app frame is correct. Record this caveat in Implementation Notes.

`recreate()` keeps ViewModels and `rememberSaveable` state, so onboarding and chat survive a switch. `isSystemInDarkTheme()` reads `LocalConfiguration`, so it already follows the override. Keeping one explicit theme flag stops a future caller from bypassing the choice.

## Verification

**Commands:**
- `./gradlew :app:testDebugUnitTest :app:assembleDebug :app:compileDebugAndroidTestKotlin :app:checkDependencyPolicy :app:compileSkillCheckKotlin :app:compileProjectsCheckKotlin` -- expected: BUILD SUCCESSFUL.
- `grep -rn "isSystemInDarkTheme" app/src/main/kotlin` -- expected: only inside `Theme.kt`'s resolution, or no match.

**Manual checks:**
- Emulator: for each of the three modes, with the phone in light and in dark mode, check:
  - Welcome, Settings, the Appearance sheet and a chat screen
  - the status bar icons
  - a Schedule date picker
  - an HTML preview (a page with `prefers-color-scheme` CSS follows the app's choice)
  - that the choice holds after a restart.
- Start a task, switch the theme mid-run: the task continues and its cards arrive.

## Implementation Notes

- **Store and state.** `ThemeModeStore` is one file, `noBackupFilesDir/theme_mode`, holding the enum name. It is read from disk on every call and written to a temp file, then renamed into place. `ThemeModeSetting` lives on `AppGraph` and keeps a `StateFlow<ThemeMode>`. Settings and Welcome both collect it, so they always agree. On API 31+ the activity is not recreated when the night bit stays the same (for example System to Light on a light phone), so a value read once at recreate would show the old choice.
- **API split.**
  - API 31+: the activity has no `attachBaseContext` override (`themeOverrideFor` returns null). The system's per-app night mode, set with `UiModeManager.setApplicationNightMode`, covers every process, including `:preview`, and the starting window. The system relaunches the activity when its night mode changes. This avoids an activity override hiding a system change.
  - API 29–30: `attachBaseContext` override plus `recreate()`. `ThemeModeSetting.choose()` returns true only in that case.
- **Start-up sync (deviation).** The system offers no public way to read back the app's night mode. So `LumynoidApp.onCreate`, in the main process on API 31+, sends the saved value every time instead of only when the two disagree. An unchanged value is a no-op. On the emulator, a cold restart with Dark saved logged one `MainActivity` `wm_on_create_called` and no `wm_relaunch_resume_activity`, and the first frame was dark.
- **Cold start, API 29–30 caveat.** The system draws the starting window from the manifest theme and the phone's night mode before app code runs. So the starting window may briefly show the phone's mode, while the first app frame is correct. API 31+ has no such window, because the system applies the per-app night mode itself.
- **Segmented control (deviation).** `LumynoidSegmented` already existed (`Components.kt`, used by Schedule's Repeat). It was reused instead of building a second one. It gained a `role` parameter (default `Role.Tab`, so Schedule is unchanged) and `selectableGroup()` on the track. Welcome passes `Role.RadioButton`. As in current Compose, a selected radio option exposes no click action: it shows as a checkable node with checked=true.
- **Theme flag.** `LumynoidTheme` reads night from `LocalConfiguration` and exposes it as `LumynoidTheme.isDark` (`LocalLumynoidDark`). The Composer reads `LumynoidTheme.isDark`. There is no `isSystemInDarkTheme` left in `app/src/main/kotlin`.
- **Recreate safety.**
  - `openApprovalNotification()` and `openResultNotification()` already clear their target, so they only run once. No `savedInstanceState` guard was needed.
  - The notification-permission prompt is gated by its prefs flag.
  - The `onStart` work only reconciles or reconnects, so repeating it is harmless.
  - The Appearance sheet's open flag uses plain `remember`, and it is cleared before the mode is applied, so the sheet does not come back open after the recreate.
- `ProvidersRoute` is now `internal`, because it takes the internal `ThemeMode`.
- **Emulator checks on redroid API 34.** System, Light and Dark were each checked against a light and a dark phone setting:
  - Welcome: segments, live follow and status-bar icons. Restart is dark from the first frame.
  - Settings row and sheet.
  - Schedule date and time pickers: Light with the phone dark gives a light picker, and the reverse.
  - HTML preview with `prefers-color-scheme` CSS: it follows the choice across reopenings.
  - Dark to System on a light phone turns the app light.
- **Pre-31 path, forced on API 34.** A temporary constant sent `themeOverrideFor`, `choose()` and the start-up sync down their pre-31 branches. The constant was reverted afterwards. On a fresh install:
  - Welcome Dark with the phone light recreated dark and stayed on Welcome.
  - Light with the phone dark held through a phone flip and a cold restart.
  - The Settings androidTest passed: recreate, row reads "Dark", and the sheet stays closed.
  - The Schedule date picker was light with the phone dark.
  - The HTML preview followed Dark, then Light, then System, with the same `:preview` pid for all three. This is the disk read working with no stale cache.
  - The real system "starting window" behaviour of API 29–30 itself was not observable this way.
- **Not verified.**
  - Switching theme in the middle of a task: there was no real provider on the emulator.
  - TalkBack itself. The androidTest checks the accessibility tree instead: one collection of three, checkable options, System checked.
- **Pre-existing failure.** `PreviewNavigationTest` fails at `await("Log")`. It is unrelated to this change. The chat has had no "Log" label since the Epic 10 restyle: the action log now opens from the ⋮ menu (`action_log_title`). The test was last changed at v0.4.0. It stops before its HTML-preview part, so it gave no coverage of the `ArtifactHtmlActivity` change; that coverage comes from the manual checks above. `OfflinePreviewWebViewTest` passes.

## Plan Change Log

## Review Triage Log

### Pass 1 (quick lens, omp openai-codex/gpt-6.2-sol high) — high 0, medium 0, low 6, false 0, maybe-false 0

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | API 31: an already-open `:preview` activity may keep the old theme when the mode changes from another window | low | reject | Reaching Settings normally finishes the preview (Back). Only split-screen with both open can hit it, and the fix is extra cross-process signalling, not a direct correction. |
| 2 | A directory at `noBackupFilesDir/theme_mode` makes `choose()` throw | low | reject | Only the app writes that private path, so nothing in the app can create the directory. The fix would be a guard for a state that was never shown to occur. |
| 3 | TalkBack cannot activate the already-selected Appearance row to close the sheet | low | reject | The sheet still closes with Back or a tap on the scrim, the same as every other sheet. The fix means reworking the selectable semantics. |
| 4 | `ThemeChoiceTest` leaves a fixture provider and the notification grant behind | low | reject | It uses the same "save a provider if none" fixture as ProjectChatSubmission, WebSourceConfirmation, ProjectDeletion and PreviewNavigation, and no androidTest expects Welcome. |
| 5 | The Settings test passes vacuously on a phone that is already dark | low | patch | True: `awaitResumedNight(true)` accepts the original activity on a dark phone. Patch: force the phone to light first and assert that light state before picking Dark. |
| 6 | The Welcome test mounts `WelcomeScreen` directly, not through `FirstRunFlow`/`MainActivity` | low | reject | The plan asks only that the segments exist with System selected, which the test checks. The wiring was checked by hand on the emulator, and a full first-run test needs a clean-data harness. |
