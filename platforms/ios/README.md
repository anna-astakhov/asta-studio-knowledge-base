# iOS

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

Native iOS apps built as portfolio projects (see [`../../studio/portfolio-strategy.md`](../../studio/portfolio-strategy.md)).

## Stack

| Area | Choice | Status |
|------|--------|--------|
| UI | SwiftUI | Decided |
| IDE and build | Xcode on Anna's Mac; Claude builds with `xcodebuild` and drives the simulator with `xcrun simctl` | Decided |
| Specs | OpenSpec with the studio schema `asta-studio` | Decided ([ADR 0001](../../decisions/0001-studio-sdd-setup.md)) |
| Minimum iOS version | Not yet decided | Decide in the first pilot |
| App architecture | Not yet decided | Decide in the first pilot |
| Persistence | Not yet decided | Decide per app; prefer the simplest that works (e.g. SwiftData or files) |
| Backend | Not yet decided | Only when an app truly needs sync or accounts |
| Monetisation | Not yet decided | Decide per app |

Each "decide in the first pilot" item becomes an ADR in [`../../decisions/`](../../decisions/README.md) so the next app starts from it.

## Checklists

- [`hig-checklist.md`](hig-checklist.md): design and accessibility checks for every screen.
- [`release-checklist.md`](release-checklist.md): before TestFlight and before App Store submission.

## Runbooks

- [`../../runbooks/new-ios-project.md`](../../runbooks/new-ios-project.md)
- [`../../runbooks/ios-testflight-release.md`](../../runbooks/ios-testflight-release.md)

## Open questions

- Apple Developer Program membership (individual or organisation) and its Account Holder: Not yet documented.
- Which Xcode version is installed: Not yet documented.
