# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@include ./AGENTS.md

## What this is

AltTab is a Windows-style alt-tab window switcher for macOS: a background agent app
(`LSUIElement`, no Dock icon) written in pure programmatic Swift 5.8 — no SwiftUI, no
Interface Builder, no `.xib`. Deployment target is **macOS 10.12**, so `#available` guards
are pervasive and required for anything newer.

It is a system-wide, low-level app: it drives other apps through the Accessibility (AX) API
and undocumented private frameworks (SkyLight, CGS). Two consequences shape almost every
design decision in the codebase:

1. **Every call into another process can block or never return.** AX calls are synchronous
   IPC against arbitrary third-party apps.
2. **The OS lies.** AX notifications get dropped, arrive out of order, or never fire.
   Large parts of the code are reconciliation and workarounds for specific macOS bugs.

Read `docs/contributing.md` for the author's own technical overview and, importantly, the
long **list of manual QA use-cases** — there is no end-to-end test suite, so that list is
the de-facto regression spec. (It is slightly stale: it mentions a `.xib` and Sparkle,
both since removed.)

## Commands

```bash
# one-time local setup
npm ci
pod install                                # Pods/ is committed, but re-run after Podfile changes
scripts/codesign/setup_local.sh            # self-signed "Local Self-Signed" cert used by the Debug config
                                           # without it, macOS re-prompts for Accessibility +
                                           # Screen Recording permission on every rebuild

# build (Debug); ai/build.sh is the same command but with a hardcoded upstream path
xcodebuild -workspace alt-tab-macos.xcworkspace -scheme Debug -configuration Debug \
  -derivedDataPath DerivedData

# run the built app with logs and the built-in benchmark harness
DerivedData/Build/Products/Debug/AltTab.app/Contents/MacOS/AltTab --logs=debug --benchmark showUi 3

# tests
scripts/run_tests.sh                       # full suite, Release config, piped through scripts/xcbeautify
xcodebuild test -workspace alt-tab-macos.xcworkspace -scheme Test \
  -only-testing:unit-tests/AppearanceTests/testComfortableWidth

# formatting / dead code
npm run format                             # see caveat below — currently a no-op
npx periphery scan                         # config in .periphery.yml

# regenerate Localizable.strings after touching any NSLocalizedString
scripts/l10n/extract_l10n_strings.sh
```

Schemes: `Debug`, `Release`, `Test`. Test target is named `unit-tests`.

CLI (talks to a running instance over a `CFMessagePort`, see `CliEvents.swift`):
`--list`, `--detailed-list`, `--focus=<wid>`, `--focusUsingLastFocusOrder=<n>`, `--show=<shortcutIndex>`.
Runtime flags: `--logs=verbose|debug|info|warning|error` (default `error`),
`--benchmark launch|showUi <count>`.

`ai/profile.sh` wraps `xctrace` for Time Profiler traces.

## Launch sequence

`src/main.swift` → CLI short-circuit → SIGTERM/SIGTRAP + `NSSetUncaughtExceptionHandler`
(all emergency paths re-enable the native cmd-tab and drain in-flight screenshots) →
`App.shared.run()`.

`applicationDidFinishLaunching` does almost nothing: preferences, the pre-start queues, and
`SystemPermissions.ensurePermissionsAreGranted()`. A timer polls Accessibility and Screen
Recording permission; **only once both pass** does `App.continueAppLaunchAfterPermissionsAreGranted()`
run the real bootstrap — background threads, panels, menubar, every `*Events.observe()`,
and `Applications.initialDiscovery()`. If Accessibility is later revoked, the app restarts
itself. When adding startup work, it almost always belongs in that function, not in
`applicationDidFinishLaunching`.

## Core state

Two global, main-thread-only arrays are the whole model:

- `Applications.list: [Application]` — one per running process worth tracking.
- `Windows.list: [Window]` — the switcher's list, **in display order**.

`Window` covers two things: a real window (`id = "wid-<CGWindowID>"`) and a *windowless app*
placeholder for a running app with no open window (`id = "pid-<pid>"`, `cgWindowId == nil`,
`isWindowlessApp == true`). Lots of code branches on `isWindowlessApp`; a windowless entry
is added/removed by `Application.addWindowlessWindowIfNeeded` / `removeWindowlessAppWindow`.

Ordering and visibility are separate concerns:

- `lastFocusOrder` is a dense 0…n-1 recency ranking, re-shuffled by `Windows.updateLastFocusOrder`.
  `Windows.sortByLevel()` seeds it from actual window z-order on first summon.
- `Windows.sort()` reorders `list` per the active shortcut's preferences (recency / creation /
  alphabetical / space) and, in search mode, by `Search.relevance`.
- `Windows.shouldDisplay(window)` = `shouldShowTheUser && Search.matches(...)`.
  `refreshIfWindowShouldBeShownToTheUser` is the single big predicate implementing the
  exceptions list and all the show/hide preferences.
- Selection is an index (`selectedWindowIndex`) **plus** a stable string target
  (`selectedWindowTarget`), so the highlight survives the list being re-sorted underneath it.

Tabbed windows are their own subsystem (`TabGroup`): inactive tabs report no position, size,
or Space, so they borrow them from the active sibling via `referenceWindowForTabbedWindow()`.

## Concurrency model — read this before touching anything async

`BackgroundWork` owns everything. Four named `Thread`s with runloops, used where an API
requires one (`CGEvent.tapCreate`, `AXObserverGetRunLoopSource`, `CFMessagePortCreateRunLoopSource`):
`axEvents`, `inputDevices`, `missionControl`, `cliMessages`. Everything else is a
`LabeledOperationQueue`. A macOS process has a soft limit of 64 threads, so
`addPotentialThreadCount` asserts the total stays ≤ 45 — adding a queue means accounting for it.

**All AX calls go off the main thread, through `AXCallScheduler.shared`.** It is not a plain
queue: `schedule(key:pid:block:)` coalesces per key (`"wid-<n>"`, `"pid-<n>"`, `"sub-app-<n>"`, …),
throttles each key to one execution per 200 ms, retries failures with 200 ms / 1 s / 2 s / 5 s
backoff for up to 60 s, and moves apps that failed once onto a separate `retryQueue` so one
hung app cannot starve the responsive ones. If you find yourself calling
`axUiElement.attributes(...)` on the main thread, that is a UI-freeze bug —
`Window.isAppMainWindow()` is a known offending TODO.

Writes back into the model always hop to main and pass through a keyed throttler
(`Applications.windowListUpdateThrottler`, `appListUpdateThrottler`, 200 ms each).
Full re-syncs go through `Applications.manualRefreshThrottler` (1 s). UI rebuilds go through
`App.refreshOpenUiAfterExternalEvent` → `refreshOpenUiThrottler` (200 ms).

`App.appIsBeingUsed` is the master flag, and anything can flip it to false mid-flight —
which is why `App.refreshUi` and `buildUiAndShowPanel` re-check it with a `guard` between
*every* step. Preserve that pattern when inserting steps.

## Events and reconciliation

`src/logic/events/` is one file per OS event source, each exposing `observe()` and/or
`toggle(_:)`: accessibility, keyboard, cursor, trackpad, scrollwheel, dock, spaces, screens,
system appearance, input source, sleep/wake, running applications, context menus, window
capture, CLI, preferences.

`AccessibilityEvents` is the primary source, but because AX notifications are unreliable,
`Applications.manuallyRefreshAllWindows()` is the safety net and does three things:
`removeZombieWindows()` (windows we still believe in that the WindowServer no longer knows —
works around Sequoia and Logic Pro bugs), `addMissingWindows()` (apps that never sent
`kAXWindowCreatedNotification`), and `reviewExistingWindows()` (re-read attributes). It runs
when the panel becomes key. When a window seems to go stale or missing, the fix usually
belongs here rather than in a new notification subscription.

## Shortcuts

Three layers, and they must stay in sync:

1. **Storage** — `Preferences`. Shortcuts are `NSKeyedArchiver` blobs under a `secureData`
   key plus a display `string`.
2. **Registry** — `ControlsTab.shortcuts: [String: ATShortcut]` keyed by control id, with
   `ControlsTab.shortcutsActions` mapping id → closure on `App`. Adding a shortcut means
   touching the defaults in `Preferences`, the action map, and the settings UI.
3. **Capture** — `KeyboardEvents`: Carbon `RegisterEventHotKey` for key-based global
   shortcuts (survives Secure Input), plus a `CGEvent.tapCreate` on `.flagsChanged` on the
   input thread for modifier-only shortcuts, plus `NSEvent.addLocalMonitorForEvents` when the
   panel has focus. `src/experimentations/README.md` tabulates why no single API suffices —
   read it before proposing a different one.

Everything funnels into `handleKeyboardEvent` (in `KeyboardEventsTestable.swift`) →
`ATShortcut.matches` → `shouldTrigger` → `executeAction`. `ATShortcut.redundantSafetyMeasures()`
exists because macOS drops and reorders key events; it re-derives the hold-key state from
`NSEvent.modifierFlags` on every event.

**Shortcut slots.** Up to 9 independent trigger configurations (`Preferences.maxShortcutCount`).
Per-slot preference keys are the bare name for slot 0 and name + `index+1` afterwards
(`Preferences.indexToName` / `nameToIndex`) — e.g. `appsToShow`, `appsToShow2`, `appsToShow3`.
`App.shortcutIndex` holds the active slot and indexes every filtering preference. Index
`Preferences.gestureIndex` (== `maxShortcutCount`) is the trackpad gesture's slot.

## Preferences

Everything is stored in `UserDefaults` as **strings**, read through `CachedUserDefaults`,
an `NSLock`-guarded cache that is self-healing: an unparseable value is deleted and the
registered default is used. Enums conform to `MacroPreference` (`src/logic/MacroPreferences.swift`)
and persist as their index into `allCases` — **reordering an enum's cases silently changes
users' settings**; add new cases at the end, or add a migration.

Writes go through `Preferences.set` / `setShortcut`, which invalidate the cache and fire
`PreferencesEvents.preferenceChanged(key)`. That function is the dispatcher for side effects
(menubar icon, gesture toggle, start-at-login plist, and the `preferencesRequiringUiReset`
list which triggers `App.resetPreferencesDependentComponents()`). Schema changes go in
`PreferencesMigrations`.

## UI

`TilesPanel` (`NSPanel`, `.nonactivatingPanel`, level `.popUpMenu`, `canJoinAllSpaces`) hosts
`TilesView`, which is a **static** class, not an instance: it holds `recycledViews: [TileView]`
indexed in parallel with `Windows.list` and mutates them in place rather than rebuilding the
view tree. `Windows.appendWindow` grows that pool. Keep it index-aligned.

`Appearance` is a static bag of resolved metrics and colors recomputed by `Appearance.update()`
on every summon, driven by `appearanceStyle` (`thumbnails` / `appIcons` / `titles`) ×
`appearanceSize` × theme. Style-specific numbers live in `thumbnailsSize` / `appIconsSize` /
`titlesSize`, with `#available(macOS 26.0)` branches for the Liquid Glass look.
`AppearanceTestable` holds the screen-geometry heuristics (and is the part that is unit-tested).

Secondary windows — Settings, About, Feedback, Permissions, Debug — each have a `shared`
singleton created lazily and a `canBecomeKey_` flag that `App.allSecondaryWindowsCanBecomeKey`
flips while hiding the panel, so they cannot steal key focus at the wrong moment.

`MainMenu` is toggled off while the panel is key, so `cmd+q` / `cmd+p` don't hit AltTab itself.

## Thumbnails

`Windows.refreshThumbnailsAsync` gates on Screen Recording permission and preferences, then
picks a backend: ScreenCaptureKit (`WindowCaptureScreenshots`, with a `cachedSCWindows` cache
because `SCShareableContent` is expensive) on macOS 14+, **except macOS 15**, which falls back
to the private-API path (`WindowCaptureScreenshotsPrivateApi`) to dodge SCK bugs — see the
comment referencing issue #5190. `ActiveWindowCaptures` counts in-flight captures and
`makeSureAllCapturesAreFinished()` drains them (up to 5 s) on exit, otherwise macOS shows
spurious permission dialogs.

## Private APIs

`src/api-wrappers/private-apis/` declares retro-engineered signatures for SkyLight and
HIServices; `config/base.xcconfig` adds `/System/Library/PrivateFrameworks` to the framework
search path. They are load-bearing: Spaces enumeration (`CGSCopyManagedDisplaySpaces`),
per-space window lists, and window focus (`_SLPSSetFrontProcessWithOptions` plus the byte-poking
`SLPSPostEventRecordTo` in `Window.makeKeyWindow`, ported from Hammerspoon). Read the README
in that folder first; these are undocumented and version-fragile.

`src/experimentations/` is a deliberate graveyard of approaches that were tried and rejected,
with the reasoning. Check it before reaching for a "new" API.

## Testing

The `unit-tests` target does **not** compile the app. It compiles only the `*Testable.swift`
files (`AppearanceTestable`, `SearchTestable`, `KeyboardEventsTestable`, `HelperExtensionsTestable`,
`CustomRecorderControlTestable`), plus `ATShortcut.swift`, plus `unit-tests/Mocks.swift`,
which re-declares stand-in `App` / `TilesPanelMock` / `TilesViewMock` types.

So making logic testable means extracting it into a `<Name>Testable.swift` with no dependency
on app singletons, and adding the file to **both** targets' Sources phases in
`alt-tab-macos.xcodeproj/project.pbxproj`. Note that some files under `unit-tests/`
(`ConcurrentScreenshots.swift`, parts of `AXUIElementTests.swift`) are exploratory benchmarks
rather than assertions.

## Localization

Source uses `NSLocalizedString`; `scripts/l10n/extract_l10n_strings.sh` regenerates
`resources/l10n/Localizable.strings` with `genstrings` (then normalizes encoding and strips
the BOM for determinism). CI runs `scripts/ensure_generated_files_are_up_to_date.sh` and
**fails if that produces a diff** — so regenerate and commit it in the same change. The ~60
per-language `.lproj` files come from POEditor and should not be hand-edited.

## CI / release

`.github/workflows/ci_cd.yml` runs on pushes to `master` (note: this checkout's branch is
`main`). It commitlints the pushed range, checks generated files, injects secrets and the
version into `Info.plist` by substituting the `#VERSION#`, `#FEEDBACK_TOKEN#`, and
`#APPCENTER_SECRET#` placeholders, then tests, builds, notarizes, and runs `semantic-release`.

Commits must follow Conventional Commits — commitlint is enforced in CI and via a husky
`commit-msg` hook, and `release.config.js` derives the version bump from the type
(every type down to `chore` and `ci` produces a patch release).

Local builds keep the literal `#VERSION#` placeholders in `Info.plist`, so `App.version` and
the feedback form are not meaningful outside CI.

## Gotchas

- `SWIFT_TREAT_WARNINGS_AS_ERRORS = YES` in `config/base.xcconfig`. Any warning fails the build.
- `ai/run.sh` and `ai/profile.sh` hardcode `/Users/lwouis/git/alt-tab-macos/...`, and
  `ai/build.sh` hardcodes `~/git/alt-tab-macos/DerivedData`. Use repo-relative paths instead.
- `.swiftformatignore` ends with a catch-all `**/*` line (deliberately — see the comment in
  that file), which `scripts/swiftformat.js` feeds to glob as an ignore pattern, so
  `npm run format` matches no files. Match the surrounding style by hand; don't "fix" the
  ignore file as a side effect of unrelated work.
- `// periphery:ignore` marks deliberately-unused declarations for the dead-code scan. Keep
  them when moving code.
- Deployment target is 10.12 while the code uses APIs up to macOS 26 — always `#available`.
- The Debug config signs with the `Local Self-Signed` identity; if
  `scripts/codesign/setup_local.sh` hasn't been run, every rebuild is a new app identity and
  macOS revokes the granted permissions.
- `Pods/` and `appcast.xml` are committed. `DerivedData/` is not (`.gitignore`).
