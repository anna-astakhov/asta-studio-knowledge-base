# lehit

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

| Field | Value |
|-------|-------|
| Type | own-product |
| Platform | ios (macOS later, rebuilt on the new shell) |
| Status | active |
| Repository | https://github.com/anna-astakhov/lehit (private) |
| Live | — (not released) |
| Client | — |
| Package | — |
| Started | 2026-10-26 |

## Goal

Collect English words while reading, without friction: select a word and a card builds itself (English definition, transcription, the sentence it came from), then learn it on the phone. Audience B1–C1, global market. This is the **first iOS pilot** (Anna, 2026-11-28): the target is an App Store release.

## Product scope

The full product stays in scope (Anna, 2026-11-28); the order of releases is not decided yet. Summary, from the project's [`docs/tech-map.md`](https://github.com/anna-astakhov/lehit/blob/main/docs/tech-map.md):

- Capture: manual "+", camera (photo of a page or object), import (song, file), iOS Action extension, Safari and Chrome extensions, macOS app.
- Card: monolingual definition from a bundled dictionary (Wiktionary), sense picked from the sentence, transcription, speech; translation only as an option.
- Learning: cards ("know / still learning") and a daily test with a five-step exercise ladder; scheduling with FSRS.
- Collecting: packs (presents you open), a collection, decks; onboarding with a "Your collection" machine and an intro pack.
- Later in the plan: widgets, CloudKit sync between devices.

## Technical state (2026-11-28)

- Base: **Lehit 2**, the latest iteration, on `main` (commit `2c2703e`). It uses native iOS controls with the iOS 26 glass (system tab bar, navigation, sheets, menus, SF Symbols); only the card, pack and deck are custom 3D objects.
- Builds with Xcode 27.2 for the iPhone simulator; runs on Anna's iPhone with a free Apple ID.
- Size: about 195 Swift files and 23k lines, 28 test files, about 100 commits.
- Minimum iOS 26 ([ADR 0003](../decisions/0003-ios-minimum-version.md)); SwiftUI with `@Observable` and a shared Swift package `VocabKit` for logic ([ADR 0004](../decisions/0004-ios-app-architecture.md)); SwiftData with a CloudKit-compatible schema, local store for now ([ADR 0005](../decisions/0005-ios-persistence.md)).
- Waiting for the Apple Developer Program: App Group (share sheet saving words), CloudKit sync, Sign in with Apple, TestFlight.
- Checks: `tools/check.sh --changed` runs only the UI states a change can break (from `tools/screen-map.txt`); the full check of `main` runs every night at 03:00 on Anna's Mac (`tools/nightly.sh`). Full check on 2026-11-28: 283 core tests and all 79 screen states green in about 17 minutes.

## App Store readiness (2026-11-28)

Done:

- Security review: no secrets; HTTPS only; parameterised SQL; no logging of user data; debug panel and launch arguments absent from Release builds.
- Privacy manifests for the app and both extensions (nothing collected or tracked); `ITSAppUsesNonExemptEncryption = NO`.
- Size limits on everything from outside (shared `.lehit` files, imports, Safari captures, Openverse downloads): `InputLimits` in `VocabKit`.

Still open:

- App icon (Anna draws it).
- **Sign-in:** the button is a stub that only marks you signed in. It stays until Anna joins the Apple Developer Program; then the real Sign in with Apple goes in (Apple's button, Apple ID check on launch, account deletion in the app). Whether token revocation gets a small server is decided then, as a new ADR (Anna, 2026-11-28). The stub must not go to App Review.
- App Group for the extensions on a real device (needs the membership).
- Bundle ID and the name "Lehit 2" (see the open question below).
- Age rating (secret cards use mild profanity), privacy policy URL, Wiktionary share-alike check.

## Where things live

- Project rules: `AGENTS.md` in the repo (English; `CLAUDE.md` points to it).
- Product and architecture: [`docs/tech-map.md`](https://github.com/anna-astakhov/lehit/blob/main/docs/tech-map.md); behaviour in [`openspec/specs/`](https://github.com/anna-astakhov/lehit/tree/main/openspec/specs).
- Open questions (77 on 2026-11-28, most for Anna): [`docs/open-questions.md`](https://github.com/anna-astakhov/lehit/blob/main/docs/open-questions.md).
- Checks: `tools/check.sh` (key-decision checks, core tests, screenshots); screens: `tools/screens.sh <screen>` opens any state with `-LehitScreen`.
- Design: Figma file "Lehit-main".
- Older local branches (`classic`, `exp/system-ui`, `feat/onboarding-2`, `feat/review-3`) stay on Anna's Mac only; everything except `exp/system-ui` is already in `main`.

## Milestones

| Date | Milestone | Record (approval revision, release tag, version) |
|------|-----------|--------------------------------------------------|
| 2026-10-26 | Project started: dictionary tooling, `VocabKit` core | first commit |
| 2026-11-23 | Lehit 2 rework: packs, collection, decks, new design system | `docs/flows/packs-collection-decks.md` |
| 2026-11-24 | Native iOS controls with glass replace custom controls | `CLAUDE.md`, key decisions |
| 2026-11-28 | Chosen as the first iOS pilot; private GitHub repo created | `main` at `2c2703e` |
| 2026-11-29 | Studio migration planned: rebuild in place on `migration/studio` as a stable library (words, progress) plus changeable mechanics (packs, decks, learning, onboarding); old Mac UI removed; OpenSpec and CI on a self-hosted runner | [investigation](../investigations/2026-11-lehit-studio-migration.md) |
| 2026-12-01 | Studio migration merged into `main` (PRs #2–#13): two stores (library, play), five LehitKit modules, one model per mechanic, OpenSpec specs, CI on `anna-mac`; installed on Anna's iPhone with every word kept. Debug test profiles (Mine, Half a year, Newcomer) for testing stages of use | [investigation](../investigations/2026-11-lehit-studio-migration.md), ADRs 0007–0008 |
| 2026-12-03 | Ukrainian word in Add word: dictionary reverse lookup (up to four English words with definitions), Apple Translation as fallback; first feature through the full studio flow after the migration (explore → spec → build → CI → archive) | PR #18, `openspec/changes/archive/2026-12-03-add-word-from-ukrainian` |

## Lessons for the studio

- The pilot's stack choices became studio defaults: ADRs 0003–0005.
- The migration became studio defaults too: a stable library and changeable mechanics ([ADR 0007](../decisions/0007-ios-library-and-mechanics.md)), CI on Anna's Mac ([ADR 0008](../decisions/0008-ios-ci-self-hosted.md)).
- Test data at scale early: a filled profile (300 words, 17k answers) found a 1.6 s redraw that 7 real words hid.

## Open questions

- Release order: which part of the full scope goes to the App Store first. Not yet decided.
- ~~Moving Lehit into the studio workflow~~: decided 2026-11-29, fully (English `AGENTS.md`, OpenSpec, pull requests). Plan and progress: [studio migration](../investigations/2026-11-lehit-studio-migration.md).
- Bundle ID: Lehit uses `com.astakhova.lehit2` (App Group `group.com.astakhova.lehit2`). The studio prefix is not decided yet; the recommended value is `com.annaastakhova` (see [`runbooks/new-ios-project.md`](../runbooks/new-ios-project.md)). Remind Anna before the first TestFlight build, since the bundle ID cannot change after the app is created in App Store Connect.
- Wiktionary CC BY-SA share-alike terms for the bundled dictionary: check before release (from the project's tech map).
