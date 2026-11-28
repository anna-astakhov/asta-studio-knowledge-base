# 0004: iOS app architecture: SwiftUI with @Observable models, logic in a local Swift package

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: accepted

Date: 2026-11-28

## Context

[`platforms/ios/README.md`](../platforms/ios/README.md) left the app architecture to the first pilot. The pilot, [Lehit](../projects/lehit.md), grew to about 23k lines with this shape:

- Views in SwiftUI; app state in `@Observable` classes (no `ObservableObject`, no third-party architecture framework).
- Domain logic (data model, dictionary, scheduling, card building) in a local Swift package, `VocabKit`, shared by the app and its extensions and tested with `swift test` in seconds.
- Views hold no business logic; design tokens and components live in one design-system folder, shown in a debug gallery of every component and state.
- Launch arguments open any screen or state for screenshots without tapping.

Anna is `familiar` with SwiftUI and new to iOS architecture, so the default must stay readable.

## Options considered

1. **Plain SwiftUI + `@Observable` + a local package for logic** (Lehit's shape): Apple's own patterns, fast tests, extensions and a Mac app reuse the core. A package is one more thing to set up.
2. **Everything in the app target**: simplest start, but logic tests need the simulator and extensions cannot share code cleanly.
3. **A framework such as The Composable Architecture**: strong structure, but a steep learning curve and a dependency, overkill for portfolio apps.

## Decision

Option 1 is the studio default for iOS apps:

- SwiftUI views, `@Observable` models, Swift 6.
- Domain logic in a local Swift package (`<App>Kit`) from day one, with unit tests (Swift Testing).
- No logic in views; design tokens and components in a design-system folder with a gallery screen.
- Debug-only launch arguments to open each screen and state, so `asta-studio-ios:ios-preview` can capture them.

A very small app may start without the package and add it when a second target (extension, widget, Mac) appears.

## Consequences

- Good: fast logic tests; extensions, widgets and a Mac app share the core; screenshots of any state for reviews and case studies.
- Bad: a package adds setup; explain it once to Anna when the next app starts.
- Update `asta-studio-ios:ios-setup` and [`runbooks/new-ios-project.md`](../runbooks/new-ios-project.md) to scaffold this shape.
