# 0003: iOS apps target iOS 26 as the minimum version

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: accepted

Date: 2026-11-28

## Context

[`platforms/ios/README.md`](../platforms/ios/README.md) left the minimum iOS version to the first pilot. The pilot is [Lehit](../projects/lehit.md). Its design uses native controls with the iOS 26 glass (Liquid Glass) and custom objects only for what the user collects. On 2026-11-28 the current release is iOS 27; Anna's apps are portfolio products for a global audience, with no legacy users.

## Options considered

1. **iOS 26** (current major minus one): glass controls and the latest SwiftUI and SwiftData APIs without availability checks; covers most active iPhones a year after release. Excludes devices that cannot run iOS 26.
2. **iOS 17 or 18**: wider reach, but the glass design needs fallbacks and `#available` branches in every screen, which doubles design and test work.
3. **iOS 27 only**: newest APIs, but excludes users who have not updated yet, for little gain.

## Decision

Option 1. New iOS apps set `IPHONEOS_DEPLOYMENT_TARGET = 26.0` (and macOS 26 for Mac targets). Shared Swift packages may declare a lower platform if they use no newer API. An app may go lower only with a reason in its own repo.

## Consequences

- Good: one design (native glass) with no fallbacks; latest SwiftUI and SwiftData.
- Bad: phones that cannot run iOS 26 are excluded.
- Review each year after the new iOS release (September): move the default to "current major minus one" with a new ADR.
- Update `platforms/ios/README.md` and the `asta-studio-ios:ios-setup` skill to use iOS 26.
