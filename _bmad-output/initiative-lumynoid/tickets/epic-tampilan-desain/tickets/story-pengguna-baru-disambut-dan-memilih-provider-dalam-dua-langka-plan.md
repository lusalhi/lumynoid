---
title: 'Pengguna baru disambut dan memilih provider dalam dua langkah'
type: feature
ticket: '2'
created: '2026-12-07'
status: built
baseline_revision: 'b59c2cbb64f24b7a3ed3c1c65b71a3442d4f92bb'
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

**Problem:** A new install opens on one long Material form (welcome text, preset chips, every field), unlike the Wonder Onboarding page.

**Approach:** On first run only, show three screens that match the Onboarding artboards (Welcome Screen, Choose Provider Screen, Enter Key Screen), in light and dark from the 10.1 tokens. They drive the existing `ProvidersViewModel` presets, form state, connection test and save, so the user still reaches the first answer without leaving the app, including through a custom URL and "Save anyway".

## Boundaries & Constraints

**Always:** Existing app behaviour and existing strings win over artboard sample text. Concretely, the primary action stays `provider_connect` ("Connect and start") calling `connect`. "Save anyway" shows only when the test failed. The key hint, test and model texts are the existing `provider_*` strings. New text goes in `strings.xml` in English. Icon buttons have a `contentDescription`. Use the 10.1 components (`PrimaryButton`, `LucideIcon`, `LumynoidIconButton`, `LumynoidTheme.colors/mono`) and `ic_lucide_*` drawables. Screens handle status-bar, navigation-bar and IME insets.

**Never:** No change to `ProvidersViewModel` logic, `connectAndSave`, the presets or their order. Add/edit provider screens are out of scope (10.5) and stay as they are. Do not build data the app lacks: no "Where do I get a key?" link, no latency figure, no "Test again" button. No Wonder status-bar art.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Fresh install | no providers | Welcome → "Add your AI key" → Choose (OpenRouter preselected) → Continue → Enter Key | No error expected |
| Pick preset | tap Groq row, Continue | form preset Groq; Key screen titled for Groq | No error expected |
| Custom URL | tap Custom URL row | `choosePreset(null)`; Key screen also shows Name and Base URL fields | missing-field errors as today |
| Back | system back on Key / Choose / Welcome | Key→Choose, Choose→Welcome, Welcome leaves the app | No error expected |
| Test fails | wrong key, Connect | failure text from `provider_test_failed`; "Save anyway" appears | Save anyway saves and opens chat |
| Success | valid key + model | chat opens on a new conversation (`onFirstRunDone`) | No error expected |

</frozen-after-approval>

## Code Map

- `app/.../app/ProviderScreens.kt:56-70` -- `ProvidersRoute`. The BackHandlers are off on first run. It calls `ProviderFormScreen(form, canCancel, firstRun, …)` at line 292, whose first-run branches are the welcome header (315-317), preset chips (325-339), key hint (340-346) and Connect/Save-anyway buttons (420-433). Also `ModelChoices` at 448, `TestResult` at 470 and `LlmError.reasonRes()` at 490.
- `app/.../app/ProvidersViewModel.kt` -- the `ProvidersState.isFirstRun` getter (line 100) and `firstRunForm()` at line 104 (OpenRouter, `makeActive`). Calls used: `choosePreset(ProviderPreset?)` 216, `edit {}` 202, `loadModels()` 229, `connect(onStarted)` 291, `save(onFirstProviderActive)` 339. `ModelsState.Loaded(catalog)` carries `CatalogModel(id, supportsTools?)`.
- `core/.../core/ProviderPresets.kt` -- `ProviderPresets.all` (openrouter, groq, gemini, openai, anthropic); `byId`.
- `app/.../app/MainActivity.kt:182-189` -- `Screen.PROVIDER` → `ProvidersRoute(..., onFirstRunDone = viewModel::providerReady)`; unchanged.
- `app/src/main/res/values/strings.xml:139-208` -- `provider_*`. `provider_welcome_title/body` (200-201) become unused once the first-run branch moves; delete them.
- Tests to keep green: `app/src/test/.../FirstRunTest.kt`, `core/src/test/.../ProviderPresetsTest.kt`, `ProviderSetupTest.kt`.
- Keys are stored with the Android Keystore (`data/.../KeystoreSecretStore.kt`), so "Stays on this phone, encrypted." is true.
- 10.1 pieces: `Theme.kt`, `Components.kt`, `res/drawable/ic_lucide_*`; the brand mark paths are in `design/logo/api-bot/mark-light.svg`.

## Tasks & Acceptance

**Execution:**
- [x] `app/.../app/Onboarding.kt` -- new: `FirstRunFlow(state, viewModel, onFirstRunDone)`. It holds an `OnboardingStep` (WELCOME, CHOOSE, KEY) in `rememberSaveable`, a `BackHandler` that steps back (enabled except on WELCOME), and the three screens specified in Design Notes. Keep the UI decisions as pure, tested functions: `OnboardingStep.previous()` (null on WELCOME); `stepAfterChoose()` (always KEY); `showsCustomFields(form)` = `form.presetId == null`; `showsSaveAnyway(form)` = `form.test is TestState.Failed`; `canContinue(form)` = `form.presetId != null`. Call `choosePreset(p)` only when `p?.id != form.presetId`, because `choosePreset` resets the model list and the test.
- [x] `app/.../app/ProviderScreens.kt` -- when `state.isFirstRun`, `ProvidersRoute` renders `FirstRunFlow`. Remove the `firstRun` parameter and its branches from `ProviderFormScreen` (add/edit keep their current look). Make `reasonRes()` internal for reuse.
- [x] `app/src/main/res/drawable/lumynoid_mark.xml`, `drawable-night/lumynoid_mark.xml` -- the mark from `mark-light.svg` (viewBox 12.8 4 74.4 93.6; flame `#ff5c9a`, visor `#0a0a0a`, eyes `#ffffff`) and from `mark-dark.svg` (visor `#2a0012`).
- [x] `app/src/main/res/values/strings.xml` -- add `onboarding_*` strings (texts in Design Notes) and remove `provider_welcome_title/body`.
- [x] `app/src/test/.../OnboardingTest.kt` -- covers the `previous()` chain, `stepAfterChoose`, `showsCustomFields` (preset vs null), `showsSaveAnyway` (Failed vs Idle/Success), `canContinue`, and that every `ProviderPresets.all` id has a description string (fails when a preset is added without one). Record in Implementation Notes which tests cover each matrix row. Fresh install is covered by `FirstRunTest` (OpenRouter preselect) and Success by `ProviderSetupTest` (`Started`).

**Acceptance Criteria:**
- Given a fresh install in light or dark mode, when the app opens, then the three screens follow the artboards' layout, type, colours and icons using the dark tokens in dark mode.
- Given an existing provider, when Providers is opened from chat, then the list and add/edit form behave and look as before this story.
- Given the Key screen with the keyboard open, when typing, then the focused field and the Connect button remain reachable by scrolling.

## Implementation Notes

Test coverage per matrix row:
- Fresh install: `FirstRunTest` (OpenRouter preselected, first-run form), `OnboardingTest.continueNeedsASelectedPreset`.
- Pick preset: `OnboardingTest.continueNeedsASelectedPreset`, `choosingAlwaysContinuesToTheKeyScreen`; the Key title per preset is a string lookup, checked on the emulator.
- Custom URL: `OnboardingTest.customFieldsShowOnlyWithoutAPreset`, `choosingAlwaysContinuesToTheKeyScreen`.
- Back: `OnboardingTest.backWalksKeyToChooseToWelcomeThenLeaves`.
- Test fails: `OnboardingTest.saveAnywayShowsOnlyAfterAFailedTest`; the failure text is checked on the emulator.
- Success: `ProviderSetupTest` (`Started`).
- Every preset has a description: `OnboardingTest.everyPresetHasADescription`.

Additions beyond the task list: `PrimaryButton` gained an optional `trailingIcon` (the Welcome Screen artboard puts the arrow after the text; existing callers are unchanged). `MAX_SUGGESTIONS` in `ProviderScreens.kt` is now internal so the onboarding model list reuses it. Custom URL, Back, then a preset would have kept the typed address (hidden on the key screen), so `onPick` clears the typed name and address first (`forNewChoice`, tested; it also clears key and model whenever the provider choice changes, so a key typed for one endpoint is never sent to another).

- Final verification 2026-12-07 after review patches: testDebugUnitTest + core:test (OnboardingTest 8/8, FirstRunTest 3/3), assembleDebug, checkDependencyPolicy (183 modules), no `provider_welcome_` left. TalkBack reading of the fields is owed to the 10.3 phone check.

## Plan Change Log

## Review Triage Log

Loop 0 — quick lens (omp gpt-6.2-sol): high 0, medium 3, low 3, false 0; 4 patched, 2 rejected.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | Key and model carry over when the user switches provider | medium | patch | `choosePreset` keeps `apiKey`/`model`; the Key screen is now separate, so a key typed for one provider is silently sent to another endpoint on test. Fix UI-side: a changed choice also clears key and model. |
| 2 | Back and provider choice stay live while Connect runs | medium | patch | `connect` captures the draft; switching provider mid-test saves the old one and lands on the edit screen. Fix: while `busy`/Running, Back (system and icon) does nothing. |
| 3 | Restored KEY step after process death shows the OpenRouter form | low | rejected | Needs process death mid-onboarding; the screen still names the provider the key goes to, and the fix needs saved form state the ViewModel does not have. |
| 4 | Body can shrink to nothing in a very short window with the keyboard | low | rejected | About 132 dp of fixed chrome; phones in portrait keep several hundred dp for the body, and the fix reshapes the layout. |
| 5 | Field label and error are not attached to the BasicTextField for TalkBack | medium | patch | Label and error are sibling `Text`s with no semantics link. |
| 6 | Custom Name value is not mono | low | patch | Design Notes: field values in mono; Name omits `mono = true`. |

## Design Notes

Common: page bg, side padding 20–24 dp. Header row is 44 dp, with a back `LumynoidIconButton` (arrow-left, 22) on the left and "Step 1 of 2" / "Step 2 of 2" (13 sp 500, text-3) on the right. Then the title (`headlineMedium` 28/34) and supporting text (15 sp, text-2). Content scrolls, and the primary button is pinned at the bottom (52 dp on Welcome, 48 elsewhere, 20–24 dp margins).

**Welcome:** hero preview (fill, radius 24, padding 18, static, not interactive).
- User bubble: bg, radius 16, right-aligned, max 250 dp. Text: "Build a tip calculator page, then summarize Bandung’s weather every morning at 7."
- Done step: 16 dp signal circle with a check. Text: "Built the page and set the schedule".
- Two action rows: bg, radius 8, 13 dp icon, text-2 12.5 sp plus mono text-3 12 sp. Rows: file-plus "Created a file" `index.html`, and calendar-clock "Scheduled a task" `daily 07:00`.
- Closing text: "Done. The preview is ready, and tomorrow’s weather will arrive at 7."
- Below the preview:
  - Wordmark row: 22 dp `inverse` tile, radius 7, holding `lumynoid_mark`, plus "Lumynoid" (16 sp 600).
  - Headline: "Your own AI agent, on your phone" (32/38 600 −0.64).
  - Body: "Chat, build things and run daily tasks with the AI key you already have. No account, no Lumynoid server in between." (16 sp, text-2).
  - Primary button: "Add your AI key" with arrow-right 18.
  - Caption: "Free and open source · Apache-2.0" (13 sp, text-3, centred).

**Choose:**
- Title: "Which AI service do you use?" Body: "Pick the one you have a key for. You can add more later."
- One bordered list: radius 14, 1 dp border, rows divided by border.
- Each row: padding 14×13, gap 12.
  - Monogram: 34 dp bg tile, 1 dp border, radius 10, first letter at 14 sp 600.
  - Name 15 sp 500 and description 13 sp text-3.
  - Radio: 20 dp. Selected = 6 dp signal ring and the row gets `fill`. Unselected = 1.5 dp border-strong.
- Descriptions:
  - openrouter "Many models, some free"
  - groq "Fast open models"
  - gemini "OpenAI-compatible endpoint"
  - openai "GPT models"
  - anthropic "Claude models, API key only"
- Last row: Custom URL. Dashed 34 dp tile with a link icon, "Any OpenAI-compatible address", chevron-right. Tapping it calls `choosePreset(null)` and goes straight to KEY.
- Tapping a preset row selects it. Primary button: "Continue with %1$s" goes to KEY. With no preset selected (after Custom URL → Key → back), no row is selected and the button reads "Continue", disabled until a row is tapped.

**Enter Key:**
- Title: "Paste your %1$s key" (custom: "Paste your API key").
- Body: "Then test it. Lumynoid only talks to %1$s with this key." (custom: "…talks to this address with this key.").
- Custom only: Name and Base URL fields above the key.
- Fields: label 13 sp 500 text-2, 48 dp box, border-strong 1 dp, radius 12; focused border is signal 1.5 dp. Values in mono.
- API key: hidden by default, with an eye/eye-off toggle (desc "Show key" / "Hide key"). Below it, a lock 12 dp icon and "Stays on this phone, encrypted." (12 sp text-2). Below that, the existing `provider_key_hint` / `provider_key_hint_custom`, or `provider_api_key_saved` when `keySaved`.
- Model: field (mono) with the existing Anthropic hint and `ModelChoices` behaviour.
  - Loaded state shows the `provider_models_loaded` count, plus a "Can use tools" chip (wrench 11, 1 dp border-strong pill, 12 sp) when the typed model's `CatalogModel.supportsTools == true`.
  - Suggestions are tappable rows in mono.
- Test status: a card (fill, radius 12, padding 12).
  - Running: spinner plus `provider_testing`.
  - Success: 18 dp signal circle with a check plus `provider_test_ok`.
  - Failed: error-soft background, error text `provider_test_failed`.
- Bottom: `PrimaryButton(provider_connect)` calls `connect(onFirstRunDone)`. When failed, a text button "Save anyway" calls `save(onFirstRunDone)`. `busy` disables both.

## Verification

**Commands:**
- `./gradlew :app:testDebugUnitTest :core:test` -- expected: pass, including OnboardingTest, FirstRunTest, ProviderPresetsTest.
- `PATCHELF=/tmp/lumynoid-patchelf-7Z5SAE/usr/bin/patchelf ./gradlew :app:assembleDebug :app:checkDependencyPolicy` -- expected: BUILD SUCCESSFUL, policy OK.
- `grep -rn "provider_welcome_" app/src` -- expected: no output.

**Manual checks (if no CLI):**
- The owner phone check is batched at 10.3. It covers a fresh install through all three screens to the first answer, a custom URL, and Save anyway, in light and dark.
