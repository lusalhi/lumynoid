---
title: 'Theme choice gets its own onboarding step'
type: feature
ticket: ''
created: '2026-12-08'
status: built
baseline_revision: '0e2d27f13c81579a16bc8a1203e0a1af4788c8ed'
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

**Problem:** The theme choice landed as a segmented control on the Welcome screen (plan-theme-choice.md, 50d9003). The owner meant a separate onboarding step that offers the choice (2026-12-08).

**Approach:**
- Remove the control from Welcome.
- Insert a "Choose a look" step right after Welcome and before the provider list, so the flow is Welcome → Look → Choose provider → Enter key.
- The step shows three large cards, System, Light and Dark, each with a mini chat preview drawn in that mode's colours.

## Boundaries & Constraints

**Owner decisions (2026-12-08):**
- The step goes right after Welcome. The step labels become "Step 1 of 3", "Step 2 of 3" and "Step 3 of 3". The Look step is 1, Choose provider 2, Enter key 3.
- Each of the three cards holds a mini preview:
  - Light: the Light tokens.
  - Dark: the Dark tokens.
  - System: split half Light, half Dark.
  - Label, plus a one-line detail on System ("Follows your phone").
  - A check on the active card.
- Tapping a card applies the theme at once.
- A Continue button at the bottom goes to Choose provider.

**Always:**
- Reuse `ThemeModeSetting` and `onThemeMode` from plan-theme-choice.md. The choice is saved and applied exactly as Settings does it.
- The mode survives the relaunch or recreate a change causes, and the flow stays on the Look step.
- Back goes from Look to Welcome, and from Choose provider to Look.
- The cards are one radio group for TalkBack.
- Body copy says the choice can be changed later in Settings.

**Never:**
- Don't change the Settings Appearance row or its sheet.
- Don't change the Welcome copy or button label, other than removing the control.
- No new dependency.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Fresh install | Tap Get started on Welcome | Look step, "Step 1 of 3", System checked | No error expected |
| Pick Dark | Tap the Dark card | App turns dark, the flow stays on Look, Dark is checked, Settings later shows Dark | No error expected |
| Continue | Tap Continue | Choose provider, "Step 2 of 3"; the key screen reads "Step 3 of 3" | No error expected |
| Back | Back on Choose provider, then Back on Look | Look, then Welcome | No error expected |

</frozen-after-approval>

## Code Map

- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/Onboarding.kt`:
  - `OnboardingStep` enum and `previous()` (line 64): add `THEME` between `WELCOME` and `CHOOSE`.
  - `FirstRunFlow` (line 112): `rememberSaveable` step; `WELCOME` now goes to `THEME`; `ChooseProviderScreen`'s `onBack` now goes to `THEME`.
  - `WelcomeScreen` (line 225): remove the `LumynoidSegmented` theme control and its two parameters. Make the function `private` again if nothing else needs it.
  - `OnboardingFrame(step = Int?)`: `ChooseProviderScreen` passes `step = 1` and `EnterKeyScreen` passes `step = 2`. Shift these to 2 and 3, and give Look 1.
  - Reuse `ScreenTitle` and `PrimaryButton` with the `ic_lucide_arrow_right` trailing icon, as Welcome does.
  - Use `PresetRow` (line 374) as the reference for the selected-card border and check style.
- `res/values/strings.xml:244`: change `onboarding_step` to "Step %1$d of 3". Add the Look title, body and System detail. Reuse `theme_mode_*` for the labels.
- `Theme.kt`:
  - `LumynoidColors.Light` and `LumynoidColors.Dark` are the token sets for the previews. Read them directly, never from `LumynoidTheme.colors`, so each card keeps its own colours whatever the current theme.
  - The `WelcomePreview` chat sample (Onboarding.kt, about line 276) is the style reference for the mini preview: a user bubble, plus an agent line with the pink check. Make it smaller and pure decoration (`clearAndSetSemantics {}`).
- `ThemeMode.kt`: `labelRes()` and `iconRes()` already exist.
- `Components.kt`: the `LumynoidSegmented` `role` parameter added in 50d9003 can stay, since Schedule uses the default.
- Tests:
  - `app/src/test/.../OnboardingTest.kt:13-17`: walking Back now goes KEY → CHOOSE → THEME → WELCOME.
  - `app/src/androidTest/.../ThemeChoiceTest.kt:98-132` (`welcomeOffersTheThreeModes…`) mounts `WelcomeScreen` with the control. Rewrite it to mount the new Look screen: three cards, one radio group, System checked, and a tap changes only local state.

## Tasks & Acceptance

**Execution:**
- [x] `Onboarding.kt`:
  - Add the `THEME` step and wire it into `FirstRunFlow` and `previous()`.
  - Add a `ThemeStepScreen` with three preview cards and Continue.
  - Remove the Welcome control.
  - Renumber the steps.
- [x] `strings.xml`: add the new strings and change "of 2" to "of 3".
- [x] `OnboardingTest.kt`: update the Back walk; assert Look's previous is Welcome and Choose's previous is Look.
- [x] `ThemeChoiceTest.kt`: retarget the onboarding test to the Look screen; assert Welcome no longer shows the theme labels.

**Acceptance Criteria:**
- Given a fresh install, when the user taps Get started, then the Look step shows three cards with previews and System is checked.
- Given the Look step, when the user taps Light while the phone is dark, then the whole screen turns light at once and stays on Look with Light checked.
- Given TalkBack on the Look step, when focus moves through the cards, then each reads as one option of a group, with its label and selected state.

## Design Notes

Each card is a row. On the left is a preview tile, about 64×48 dp: rounded, with a 1 dp border, filled with that mode's `bg`. The tile holds:
- a small `fill`-coloured user bubble
- a pink `signal` dot with a short text bar

For System, the tile is clipped into a left Light half and a right Dark half. On the right are the label (and the System detail), then the check when selected. A selected card gets the `PresetRow`-style emphasis.

## Verification

**Commands:**
- `./gradlew :app:testDebugUnitTest :app:assembleDebug :app:compileDebugAndroidTestKotlin :app:checkDependencyPolicy` -- expected: BUILD SUCCESSFUL.

**Manual checks:**
- On the emulator, run the first-run flow: Welcome (no control), Look, then Choose provider, then Key.
- On Look:
  - The cards render correctly in light and dark mode.
  - Picking a card applies it.
  - The step labels read 1/2/3 of 3.
  - Back works across the steps.

## Implementation Notes

- `WelcomeScreen` stays `internal`. The androidTest mounts it to prove the theme labels are gone. `ThemeStepScreen` is `internal` for the same reason.
- The mini-chat user bubble uses each palette's `fillStrong`, not `fill`. At 30×10 dp, `fill` on `bg` (F4F4F4 on white, 171717 on 0A0A0A) was close to invisible.
- Under the dot-and-bar line, the mini chat adds a second, longer `borderStrong` bar. It reads as a two-line agent reply; the Design Notes list only one bar.
- The System tile draws the Light chat, then the Dark chat clipped to the right half with `drawWithContent { clipRect(left = width / 2) }`.
- Active card: `fill` background, `borderStrong` outline, and a 20 dp `signal` circle with an `onSignal` check. Inactive cards show the `PresetRow`-style empty 1.5 dp `borderStrong` ring.
- `FirstRunFlow`'s `rememberSaveable` step now comes before the `state.form ?: return`, so the step is restored even if the form is missing for a frame after a recreate. The old order was not tried on a device, so this is a precaution, not a fix for an observed bug.
- The KDoc that still mentioned the theme on Welcome (`ThemeMode.kt`, `ProvidersRoute`) now says the first-run look step.

## Plan Change Log

## Review Triage Log

### Pass 1 (quick lens, omp openai-codex/gpt-6.2-sol high) — high 0, medium 0, low 2, false 0, maybe-false 0

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | The preview tile's outline uses the app's `border` token rather than the preview palette | low | reject | The outline frames the tile against the card, which is drawn in the app's theme, so it has to follow the app. The tile's contents (bg, bubble, dot, bars) read only their fixed palette, as required. |
| 2 | `ThemeChoiceTest` look test could time out on a short viewport where the Dark card sits below the fold | low | reject | Test-only. The three cards end at about 600 dp, and it passes on the target device. A scroll helper would be a guard for a device class that is not in use. |
