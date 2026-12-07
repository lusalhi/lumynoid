---
title: 'App memakai warna, font, dan ikon Lumynoid'
type: feature
ticket: '1'
created: '2026-12-07'
status: built
baseline_revision: '8c25ef4664124b087de8e1f3053e0322bf1d4e5d'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 1
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The app uses stock Material 3 with wallpaper (dynamic) colours, the platform font, text-only buttons and the default Android launcher icon, so nothing looks like Lumynoid.

**Approach:** Replace dynamic colour with fixed light and dark themes built from the Wonder "Lumynoid — Monochrome + Pink" Foundations tokens, including the window background shown while the app opens. Bundle Geist and Geist Mono, add the adaptive launcher icon from `design/logo/api-bot/`, and provide shared components (buttons, top app bar, cards, icon) plus the Lucide icons the design uses, each with its licence. Existing screens pick up the theme automatically; rebuilding screens with the new components is stories 10.2–10.5.

## Boundaries & Constraints

**Always:** Light/dark follows the system setting. Every token value comes from the Foundations page (copied in Design Notes). Third-party files ship with their licence text inside the APK and are listed in a repo `NOTICE`. New user-visible text goes in `strings.xml`. Keep `LumynoidTheme(content)` name and signature so all seven call sites compile unchanged.

**Never:** No Maven dependency for fonts or icons (no `material-icons-extended`, no Lucide library). No new screens, settings or behaviour (no in-app theme switch, no licences screen). Do not restyle individual screens or swap their buttons in this story (the only per-screen edit is `FontFamily.Monospace` → Geist Mono). Do not touch Approval/Result activities' `Theme.NoDisplay`.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Light | system light, any wallpaper, SDK 29–37 | background `#ffffff`, primary actions pink `#d61f69`, text Geist | No error expected |
| Dark | system dark | background `#0a0a0a`, primary `#ff5c9a`, on-primary `#2a0012` | No error expected |
| Wallpaper change | SDK ≥ 31, user changes wallpaper | app colours unchanged | No error expected |
| Cold start | app launched from launcher | window/splash background is the theme bg, no white flash in dark | No error expected |
| Themed icons | Android 13+ themed icons on | launcher shows the one-colour mark | No error expected |

</frozen-after-approval>

## Code Map

- `app/src/main/kotlin/dev/lusalhi/lumynoid/app/MainActivity.kt:357-368` -- current `LumynoidTheme` (dynamic colour); move out, imports at lines 15, 27-30.
- Theme call sites (must still compile): `MainActivity.kt:54`, `ArtifactHtmlActivity.kt:49`, `src/skillCheck/.../SkillCheckActivity.kt:76`, `src/projectsCheck/.../ProjectsCheckActivity.kt:63`, androidTest `WebSourceConfirmationTest.kt:331`, `SkillRuntimeUiTest.kt:267`, `SkillDiscoveryUiTest.kt:240`.
- `app/src/main/res/values/themes.xml` -- `Theme.Lumynoid` (parent `android:Theme.DeviceDefault.DayNight`); no colors.xml, no values-night.
- `app/src/main/AndroidManifest.xml:13-19` -- `<application>` has no `android:icon`/`roundIcon`; no mipmap dirs exist.
- `design/logo/api-bot/` -- `mark-light.svg` (viewBox `12.8 4 74.4 93.6`, 4 paths: flame `#ff5c9a`, visor `#0a0a0a`, eyes `#fff`), `mark-mono.svg` (evenodd, one colour), `icon-light.svg` (512 canvas = 72 dp visible area, white tile, mark at `translate(88.59,85.91) scale(3.348)`).
- `gradle/dependency-policy.gradle.kts`, `.github/scripts/check_dependency_policy.py` -- AD-17 check on Maven deps only; must stay green.
- `app/src/main/assets/` -- holds only `skills/`; licences go in a new `licenses/`.
- Screens use `MaterialTheme.colorScheme` / `.typography` directly; no Icons, Scaffold or TopAppBar anywhere.
- Sources: Geist v1.9.2 static TTFs at `github.com/vercel/geist-font` `fonts/Geist/ttf/`, `fonts/GeistMono/ttf/`, licence `OFL.txt`; Lucide v1.88.0 `lucide-icons-1.88.0.zip` release asset, licence `LICENSE` (ISC).

## Tasks & Acceptance

**Execution:**
- [ ] `app/src/main/res/font/` -- add geist_regular, geist_italic, geist_medium, geist_semibold, geist_bold, geistmono_regular, geistmono_medium (.ttf) -- the weights the type scale uses plus markdown italic/bold.
- [ ] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/Theme.kt` -- new: `LumynoidColors` (all tokens, light+dark), pure `lumynoidColorScheme(dark: Boolean): ColorScheme`, `Typography` (start from `Typography()`, set Geist on all 15 slots, then override the mapped roles), `Shapes`, `LocalLumynoidColors`, `LumynoidTheme` (no dynamic colour); remove the old function and unused imports from `MainActivity.kt`.
- [ ] `ArtifactPreviewScreen.kt:52,85,123`, `ToolCards.kt:388`, `ActionLogScreen.kt:242`, `MarkdownBubble.kt` -- replace `FontFamily.Monospace` with the theme's Geist Mono family; no other change to these screens. In `MarkdownBubble.kt` keep the library's own defaults and swap only the family: `code = bodyMedium.copy(fontFamily = mono)`, `inlineCode = bodyLarge.copy(fontFamily = mono, fontSize = TextUnit.Unspecified)` (inline code inherits the surrounding size).
- [ ] `app/src/main/kotlin/dev/lusalhi/lumynoid/app/Components.kt` -- new: `PrimaryButton`, `SecondaryButton`, `LumynoidTopBar` (nav icon, centred title, actions; 56 dp total including the bottom border), `LumynoidCard` (default / approval), `LucideIcon` -- specs in Design Notes; every icon button takes a `contentDescription`.
- [ ] `scripts/lucide_to_vector.py` -- new, stdlib only: convert Lucide SVGs (path, circle, ellipse, line, polyline, polygon, rect incl. rx) to VectorDrawable XML; viewport 24, stroke `#FF000000`, width 2, round cap/join. Args: the unzipped Lucide icons dir, output dir, icon names. Exit non-zero on a missing icon name, any unhandled element/attribute, or a shape element that has child elements or non-whitespace text (no silent skip). Has `--self-test`. Download the release zip into its own empty scratch dir and run the script with `python3 -I`; it writes `app/src/main/res/drawable/ic_lucide_<name>.xml` (hyphens → underscores) for the icon list in Design Notes.
- [ ] `app/src/main/res/drawable/ic_launcher_foreground.xml`, `ic_launcher_monochrome.xml`, `res/mipmap-anydpi-v26/ic_launcher.xml`, `ic_launcher_round.xml`, `res/values/colors.xml` -- adaptive icon: white background, colour mark foreground, mono mark monochrome; mark placed as in `icon-light.svg` mapped to the 108 dp viewport (scale 0.4708, translate 30.458, 30.081).
- [ ] `app/src/main/AndroidManifest.xml` -- `android:icon="@mipmap/ic_launcher"`, `android:roundIcon="@mipmap/ic_launcher_round"`.
- [ ] `res/values/colors.xml`, `res/values-night/colors.xml`, `res/values/themes.xml`, `res/values-night/themes.xml` -- `lumynoid_bg` and `lumynoid_signal` light/dark; `android:windowBackground` uses `lumynoid_bg` so cold start matches. Set `android:datePickerDialogTheme` and `android:timePickerDialogTheme` on `Theme.Lumynoid` to a picker dialog style (parent `android:Theme.Material.Light.Dialog` in values/, `android:Theme.Material.Dialog` in values-night/) with `android:colorAccent=@color/lumynoid_signal` and `android:colorBackground=@color/lumynoid_bg`, so the framework date/time pickers that `ScheduleScreen.kt:549-585` opens without a theme id stop using the wallpaper accent. Do not edit `ScheduleScreen.kt`.
- [ ] `app/src/main/assets/licenses/` (`geist-OFL.txt`, `lucide-LICENSE.txt`) and repo-root `NOTICE` -- licence texts as fetched; NOTICE names component, version, source URL, licence, path.
- [ ] `app/src/test/kotlin/dev/lusalhi/lumynoid/app/ThemeTest.kt` -- via `lumynoidColorScheme(false/true)`: light and dark schemes map primary, onPrimary, background, onSurface, error, outline, secondaryContainer and onSecondaryContainer to the token values.

**Acceptance Criteria:**
- Given a debug install, when viewed in the launcher, then the Lumynoid mark on a white tile shows (and the one-colour mark with themed icons on).
- Given light or dark system mode, when any existing screen opens, then text is Geist and buttons, switches and selections use the pink signal colour on monochrome surfaces.
- Given SDK ≥ 31, when the wallpaper changes, then app colours do not change.
- Given the built debug APK, when its assets are listed, then `assets/licenses/geist-OFL.txt` and `assets/licenses/lucide-LICENSE.txt` are present.

## Implementation Notes

- Built by a Sonnet subagent. Theme lives in `Theme.kt` (`LumynoidColors`, `lumynoidColorScheme`, `LumynoidTheme` object with `colors`/`mono`/`monoFamily`); components in `Components.kt` add a 44 dp `LumynoidIconButton` that requires `contentDescription`.
- Lucide 1.88.0 renamed three listed icons: `trash-2`→`trash`, `circle-alert`→`circle-exclamation-point`, `triangle-alert`→`triangle-exclamation-point`. The script resolves them through each icon's `.json` aliases and keeps the requested file names (trash_2 still has the two inner lines).
- `key-round` has a `fill="currentColor"` dot; the script allows that fill only.
- Tertiary roles are unmapped in the design; set to neutral tokens (text-2, fill-strong) so no stock purple shows.
- No `windowSplashScreenBackground`: the Android 12+ splash takes a single-colour `windowBackground`.
- Top bar does not apply status-bar insets; callers (10.2+) handle them.
- `:app:lintDebug` has 2 pre-existing errors (`debug_network_security_config.xml:5`, `ScheduleScreen.kt:732`), not in CI; new icons show as UnusedResources until 10.2–10.5 use them.
- Matrix audit: Light and Dark rows are covered by `ThemeTest`; Wallpaper is structural (`lumynoidColorScheme` takes no Context, no dynamic scheme left); Cold start and Themed icons are device-only and go to the owner phone check at 10.3. The APK content check confirms the launcher drawables and colours ship.
- Verification run 2026-12-07: testDebugUnitTest (ThemeTest 3/3), assembleDebug, checkDependencyPolicy (183 modules), self-test and 60 icons all pass.
- Loop 1 re-derived from stash `10.1 keep` (apply, not pop): secondaryContainer/onSecondaryContainer → signal/on-signal; `Theme.Lumynoid.PickerDialog` (values/ and values-night/) with `lumynoid_signal` accent for the framework date/time pickers; markdown `code`/`inlineCode` keep upstream sizes; top bar row 55 dp + 1 dp border; converter rejects shapes with children or text.
- Loop 2 patches: `statusBarColor`/`navigationBarColor` = `lumynoid_bg` and light-bar flags from `@bool/lumynoid_light_bars` (values/values-night `bools.xml`), because the app does not call `enableEdgeToEdge`; converter requires every Lucide root attribute and rejects non-finite numbers.
- Simplify pass: dropped a redundant `defaultMinSize` on the two buttons (`height` already fixes 48 dp).
- Final verification 2026-12-07: testDebugUnitTest (ThemeTest 3/3), assembleDebug, checkDependencyPolicy (183 modules), APK has licences, 7 fonts and launcher icon, converter self-test passes, 60 icons.

## Plan Change Log

- Loop 1 (2026-12-07), quick review via omp gpt-6.2-sol. Triggers: (1) selected `FilterChip`s (`ProviderScreens.kt:328-338`, `ScheduleScreen.kt:509-526,642-647`) stayed grey because `secondaryContainer` mapped to fill-strong; (2) the framework `DatePickerDialog`/`TimePickerDialog` in `ScheduleScreen.kt:549-585` inherit `DeviceDefault` and its wallpaper accent on Android 12+. Amended: `secondaryContainer`/`onSecondaryContainer` → signal/on-signal; picker dialog themes via `themes.xml`; plus the patch-level fixes for markdown code sizes, 56 dp top bar and nested SVG children. Known-bad state avoided: pink-less selections and wallpaper-coloured pickers. KEEP: apply `git stash` entry `10.1 keep` first (it holds the whole first build: fonts, licences, NOTICE, Theme.kt, Components.kt, converter script, 60 icons, launcher icon, manifest, colors, ThemeTest) and change only what this entry names; do not re-download or regenerate anything else.

## Review Triage Log

Loop 1 — quick lens (omp gpt-6.2-sol): high 0, medium 2, low 4, false 0; 2 rejected, 1 deferred.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | Selected FilterChips stay grey | medium | bad_plan | M3 FilterChip selected uses secondaryContainer; plan mapped it to fill-strong; design Chip Selected is signal fill. |
| 2 | Framework date/time pickers keep wallpaper accent | medium | bad_plan | `ScheduleScreen.kt:549-585` passes no theme id, so they resolve `datePickerDialogTheme`/`timePickerDialogTheme` from `DeviceDefault.DayNight`; plan did not cover them. |
| 3 | `*Fixed` colour roles keep stock values | low | rejected | No component the app uses reads them, and the design defines no values for them. |
| 4 | Unchecked switch thumb/outline low contrast | low | defer | Real drop vs stock `outline`; fixing needs per-screen switch styling, which belongs to 10.4/10.5. |
| 5 | Markdown inline code fixed at 16sp; code fence 14→13sp | low | bad_plan (folded into loop 1) | Upstream v0.46.0 `inlineCode = text.copy(fontSize = Unspecified)`, `code = bodyMedium`; plan said "no other change". |
| 6 | Top bar is 57 dp | low | bad_plan (folded into loop 1) | 56 dp Layout plus a 1 dp divider in one Column. |
| 7 | Actions can overlap nav slot on a very narrow bar | low | rejected | Needs ~4 actions in a 200 dp bar; no caller yet, and the fix adds layout logic. |
| 8 | Converter ignores children nested inside a shape | low | bad_plan (folded into loop 1) | Only direct children of `<svg>` are checked; a one-line check closes it. |

Loop 2 — quick lens (omp gpt-6.2-sol): high 0, medium 1, low 6, false 0; 3 patched, 3 deferred, 1 rejected. Loop-1 rows were not re-raised.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | Status bar can follow the wallpaper on Android 12–14 | medium | patch | No `enableEdgeToEdge`; `Theme.Lumynoid` inherits `DeviceDefault.DayNight` status/navigation bar colours. Fix: theme sets `statusBarColor`/`navigationBarColor` to `lumynoid_bg` and light-bar flags per mode. |
| 2 | Date/time pickers still use platform fonts | low | defer | Framework widgets with fixed text appearances; pre-existing, colour (the wallpaper AC) is fixed. |
| 3 | Unfocused `OutlinedTextField` border below 3:1 | low | defer | Border is `border-strong`, the design's own Field Box colour; a design-level contrast question for the owner. |
| 4 | Pink label/TextButton on M3 Card ≈ 4.1:1 in light | low | defer | `ProviderScreens.kt:133-150` uses default Card (`surfaceContainerHighest` = fill-strong); 10.5 rebuilds that screen with design cards on bg. |
| 5 | Top bar 141 px instead of 140 at density 2.5 | low | rejected | One pixel from per-child rounding; not perceivable, and the fix rewrites the border drawing. |
| 6 | Converter accepts a root that omits paint attributes | low | patch | Only present attributes are validated; require every Lucide root attribute. |
| 7 | Converter writes `inf` for an out-of-range number | low | patch | `float('1e999')` is infinite and `fmt` prints it; reject non-finite numbers. |

## Design Notes

Tokens (light / dark): bg `#ffffff`/`#0a0a0a`; fill `#f4f4f4`/`#171717`; fill-strong `#e9e9e9`/`#242424`; border `#e4e4e4`/`#262626`; border-strong `#cfcfcf`/`#3b3b3b`; text `#0a0a0a`/`#fafafa`; text-2 `#4f4f4f`/`#ababab`; text-3 `#6e6e6e`/`#8c8c8c`; signal `#d61f69`/`#ff5c9a`; on-signal `#ffffff`/`#2a0012`; signal-soft `#fdf0f5`/`#2a0e19`; signal-text `#9b1248`/`#ff9cc2`; error `#b42318`/`#f97066`; error-soft `#fef3f2`/`#2a1210`; inverse `#0a0a0a`/`#fafafa`; on-inverse `#ffffff`/`#0a0a0a`. Radii: card 14, composer 22, field 12, command field 10.

M3 mapping: primary=signal, onPrimary=on-signal, primaryContainer=signal-soft, onPrimaryContainer=signal-text; secondary=text, onSecondary=on-inverse, secondaryContainer=signal, onSecondaryContainer=on-signal (selected `FilterChip` = design Chip Selected; the app's only `secondaryContainer` readers are FilterChips, its CircularProgressIndicators are indeterminate with a transparent track); background/surface/surfaceContainerLowest=bg, surfaceContainer*/surfaceVariant=fill, surfaceContainerHighest=fill-strong; onBackground/onSurface=text, onSurfaceVariant=text-2; outline=border-strong, outlineVariant=border; error/errorContainer=error/error-soft, onError=on-signal(light)/on-inverse(dark), onErrorContainer=error; inverseSurface=inverse, inverseOnSurface=on-inverse, inversePrimary=signal of the other mode. Extra tokens (text-3, signal-text, fill-strong) via `LocalLumynoidColors`.

Type (Geist unless noted): headlineLarge 30/36 600 −0.3sp; headlineMedium 28/34 600 −0.28sp; titleLarge 17/22 600; titleMedium 15/20 500; bodyLarge 16/24 400; bodyMedium 14/20 400; bodySmall 13/18 400; labelLarge 15/20 500; labelMedium 13/18 500; labelSmall 12/16 500. Mono "data" style: Geist Mono 13/18 400, exposed as `LumynoidTheme.mono` (or equivalent).

Components: Primary = h48 pill, signal fill, on-signal 15sp 500. Secondary = h48 pill, 1dp border-strong, text. Top bar = h56, 1dp bottom border, 44dp icon slots (nav icon 22dp, actions 20dp), title titleLarge centred, single line ellipsis. Card default = bg, 1dp border, radius 14, padding 16; approval = signal-soft, 1.5dp signal border. Icon = `painterResource` tinted `LocalContentColor`, size parameter.

Lucide set (from the design pages): menu, ellipsis-vertical, arrow-left, arrow-right, arrow-up, x, plus, square, check, chevron-right, chevron-down, chevron-up, clock, trash-2, globe, file-plus, file-text, file-x, files, folder, folder-plus, calendar-clock, calendar-plus, shield-check, circle-alert, triangle-alert, info, eye, eye-off, lock, link, external-link, key-round, wrench, package, loader-circle, circle-dashed, ban, square-terminal, terminal, code, message-square, copy, image, shuffle, search, scroll-text, pencil, settings, share-2, smartphone, bell, moon, gauge, hard-drive-download, wifi-off, octagon-x, fingerprint-pattern, puzzle, battery-charging. (Wallet, sun, bug skipped: screens not built.)

Launcher dark: Android launchers do not switch adaptive icons by night mode, so one light tile plus the monochrome layer is used.

## Verification

**Commands:**
- `./gradlew :app:testDebugUnitTest` -- expected: pass, including ThemeTest.
- `PATCHELF=<patchelf 0.18.0> ./gradlew :app:assembleDebug` -- expected: BUILD SUCCESSFUL.
- `./gradlew :app:checkDependencyPolicy` -- expected: pass, no new Maven deps.
- `unzip -l app/build/outputs/apk/debug/*.apk | grep -E 'licenses/|res/.*geist|ic_launcher'` -- expected: licences, fonts and icon present.
- `python3 -I scripts/lucide_to_vector.py --self-test` -- expected: pass.
- `ls app/src/main/res/drawable/ic_lucide_*.xml | wc -l` -- expected: 60.

**Manual checks (if no CLI):**
- Owner phone check is batched at 10.3 (epic Decision 2026-12-07).
