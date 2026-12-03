# iOS

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

Native iOS apps: Anna's own products.

## Stack

| Area | Choice | Status |
|------|--------|--------|
| UI | SwiftUI | Decided |
| IDE and build | Xcode 27.2 (27B52) on Anna's Mac; Claude builds with `xcodebuild` and drives the simulator with `xcrun simctl` | Decided |
| Specs | OpenSpec with the studio schema `asta-studio` | Decided ([ADR 0001](../../decisions/0001-studio-sdd-setup.md)) |
| Minimum iOS version | iOS 26 | Decided ([ADR 0003](../../decisions/0003-ios-minimum-version.md)) |
| App architecture | SwiftUI + `@Observable`, domain logic in a local Swift package | Decided ([ADR 0004](../../decisions/0004-ios-app-architecture.md)) |
| Persistence | SwiftData with a CloudKit-compatible schema, local first | Decided ([ADR 0005](../../decisions/0005-ios-persistence.md)); tiny apps may use files |
| Library and mechanics | User data in a stable library module and store; changeable mechanics in their own modules and store, referring by ID | Decided ([ADR 0007](../../decisions/0007-ios-library-and-mechanics.md)) while mechanics still change |
| CI | Self-hosted GitHub runner on Anna's Mac; changed-files gate on PRs, full gate nightly | Decided ([ADR 0008](../../decisions/0008-ios-ci-self-hosted.md)) |
| Backend | Not yet decided | Only when an app truly needs sync or accounts |
| Monetisation | Not yet decided | Decide per app |

The first pilot is [Lehit](../../projects/lehit.md). Each "decide in the first pilot" item became an ADR in [`../../decisions/`](../../decisions/README.md) so the next app starts from it.

## Pitfalls

- **Apple Translation framework does not run in the simulator** (iOS 26/27): `.translationTask` shows "Translation is not supported on simulated devices". Design the fallback state so it is testable in the simulator; check the translator on a device (Lehit, 2026-12-03).
- **The simulator's text input tool cannot type Cyrillic.** For UI tests and screenshots, prefill the field through a debug launch state instead (Lehit, 2026-12-03).

## Checklists

- [`hig-checklist.md`](hig-checklist.md): design and accessibility checks for every screen.
- [`release-checklist.md`](release-checklist.md): before TestFlight and before App Store submission.

## Runbooks

- [`../../runbooks/new-ios-project.md`](../../runbooks/new-ios-project.md)
- [`../../runbooks/ios-testflight-release.md`](../../runbooks/ios-testflight-release.md)

## Accounts

- Apple Developer Program: **not enrolled yet** (2026-11-28). Simulator and Anna's own device work with a free Apple ID; TestFlight and App Store need the paid membership first.

## Open questions

- Individual or organisation membership when Anna enrols: Not yet documented.
