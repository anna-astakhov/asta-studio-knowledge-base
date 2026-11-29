# Lehit studio migration

Owner: Anna Astakhova | Last reviewed: 2026-11-29 | Status: open

Time box: the audit and plan took one session (2026-11-29). The migration runs as a series of OpenSpec changes on one branch; this page tracks it until the merge into `main`, then the lasting facts move to ADRs and the project card.

## Question

How do we rebuild [Lehit](../projects/lehit.md), built before the studio setup, so that its structure and architecture are simple, follow Apple's guidelines and the studio approach ([ADR 0001](../decisions/0001-studio-sdd-setup.md), [0004](../decisions/0004-ios-app-architecture.md), [0005](../decisions/0005-ios-persistence.md)), without losing working features or Anna's data on her iPhone?

## Observations (audit of `main` at `417fbf1`)

What is sound and stays:

- `VocabKit` core: SwiftData model that already follows the CloudKit rules, append-only `ReviewLog` as the FSRS source of truth, FSRS through `swift-fsrs` pinned to a commit, the exercise ladder, the dictionary lookup and card builder, `InputLimits` for everything from outside. 27 test files, 290 `@Test`s, about 40 s.
- Inbox pattern: extensions never import SwiftData (checked by a script).
- Local gate `tools/check.sh` (key-decision greps → core tests → builds → UI states), `--changed` picks UI states from `tools/screen-map.txt`, nightly full run on Anna's Mac.
- Launch arguments open any of 79 states (`-LehitScreen`), UI tests check each state's texts, VoiceOver labels and 44 pt tap targets.
- Privacy manifests, no secrets, design tokens and `SmoothRect` corners enforced by checks.

What needs work:

| # | Problem | Why it matters |
|---|---------|----------------|
| 1 | Two UIs in one target: the old look (`Lehit/Screens`, `Lehit/Mac`, 26 files under `#if os(macOS)`) and the iPhone shell (`Lehit/Shell`) | Every core change must keep both building; the old UI keeps the retired `Folder` model alive |
| 2 | `AppModel` does everything (store, packs, onboarding, toasts, debug, demo) and screens re-fetch the store on every render through a `revision` counter (70 calls from views, no `@Query`) | Hard to read, slow on large collections, logic hides in the app target |
| 3 | Logic in the app target has no unit tests (`AppModel+Packs`, `AppModel+Onboarding`, `TestModel`, photo scan decisions) | Only UI tests notice when it breaks, and they are slow |
| 4 | `VocabKit` builds in Swift 5 language mode while the app is Swift 6 | ADR 0004 says Swift 6; data races are not checked in the core |
| 5 | Design system lives in `Shared/` and joins targets by folder membership; 19 of its files import `VocabKit` | The boundary between design and logic is not visible; extensions pick files by hand |
| 6 | Retired `Folder` model, folder-to-deck migration and the `.lehit` folder file are still in the schema and tests | Dead code in the one place that is hard to change after release |
| 7 | Project rules are a 38 KB `CLAUDE.md` in Ukrainian; behaviour lives in `docs/flows/*.md`; no OpenSpec; commits are plain sentences; it links to a design-rules skill that no longer exists (`anna-design-rules`, now [`../design/rules.md`](../design/rules.md) + `design-audit`) | The studio skills (`spec`, `build`, `checks-runner`, `code-reviewer`) cannot read the project the way they expect |
| 8 | No CI on GitHub: checks run only through the pre-commit hook and the nightly job | A pull request has no green or red status to merge on |
| 9 | Project agents duplicate studio agents: `test-runner` (= `checks-runner`), `rules-reviewer` (= `code-reviewer` with `AGENTS.md`) | Two versions drift |

## Decisions (Anna, 2026-11-29)

1. **Rebuild in place, on one migration branch.** All migration changes land on `migration/studio`; it merges into `main` once, after the full check, a screenshot comparison of every state and Anna's own pass on the iPhone. `main` stays what is on the phone until then.
2. **Structure and module boundaries matter more than the number of tests.** Each test must guard a spec scenario; tests of deleted code and duplicates go.
3. **The old Mac UI is deleted.** Mac comes back later, built on the new shell. The app target becomes iOS only for now.
4. **Lehit moves fully to the studio workflow:** English `AGENTS.md` (`CLAUDE.md` points to it), OpenSpec specs replace `docs/flows/`, Conventional Commits, changes through pull requests.
5. **CI runs on Anna's Mac as a GitHub self-hosted runner:** free, and the same Xcode 27 as local builds. The cost: the Mac must be on for a pull request to get its checks.

## Target structure

```
lehit/
├─ AGENTS.md  CLAUDE.md (→ AGENTS.md)  README.md
├─ openspec/                 config.yaml, schemas/asta-studio/, specs/<capability>/, changes/
├─ Lehit.xcodeproj
├─ App/                      the iOS app target
│  ├─ LehitApp.swift
│  ├─ Shell/                 tab bar, "+", routing, toasts, sheets host
│  ├─ Features/<Feature>/    <Feature>View.swift + <Feature>Model.swift (@Observable, thin)
│  ├─ Services/              Apple frameworks: speech, notifications, camera and Vision, motion
│  ├─ Debug/                 launch arguments, demo data, debug panel (DEBUG only)
│  └─ Resources/             assets, dictionary, sounds, Info.plist, PrivacyInfo
├─ Extensions/Action/  Extensions/Safari/
├─ Packages/LehitKit/
│  ├─ Sources/LehitCore/     model, dictionary, cards, review (FSRS, ladder), packs, decks, capture, onboarding rules
│  ├─ Sources/LehitDesign/   tokens, components, 3D objects, galleries (depends on LehitCore)
│  └─ Tests/LehitCoreTests/
├─ UITests/
├─ tools/                    check.sh, screens.sh, affected.sh, nightly.sh, dictionary/
├─ docs/                     open-questions.md, accessibility.md, decisions/ (project-only ADRs)
└─ .github/workflows/checks.yml   on the self-hosted runner
```

Features: Home, Collection, Packs, Decks, Word, AddWord, Camera, Import, Cards, Test, Onboarding, Settings.

Rules of the structure: views hold no logic; a feature model reads through `LehitCore` and keeps no copy of the store; anything that decides (what is due, what a pack holds, ladder steps) lives in `LehitCore` with tests; `LehitDesign` never touches SwiftData writes; extensions use `LehitCore` capture types and `LehitDesign` only.

Simplest version considered: keep `Shared/` as a folder instead of the `LehitDesign` target. Rejected because the folder hides which target owns which file and the extensions already need a subset of it; a package target makes the boundary a compile error instead of a convention.

## Migration plan

Each step is one OpenSpec change on its own `change/<name>` branch, with a pull request into `migration/studio`. Every change keeps the app working, and the checks pass before its pull request merges.

| Step | Change | What happens | Behaviour change |
|------|--------|--------------|------------------|
| 0 | `adopt-studio-workflow` | English `AGENTS.md` with the key decisions and commands; `CLAUDE.md` → `AGENTS.md`; OpenSpec with the `asta-studio` schema; retire `test-runner` and `rules-reviewer` (keep `dictionary-checker`, `swift-implementer`); fix the design-rules link; self-hosted runner and `checks.yml` (key-decision checks, core tests, iOS build, `--changed` UI states); `main` and `migration/studio` protected | none (`skip_specs`) |
| 1 | `baseline-specs` | `docs/flows/*.md` become `openspec/specs/<capability>/spec.md` describing today's behaviour with scenarios; each scenario names the test that guards it or is marked untested; `docs/flows/` removed; open questions stay in `docs/open-questions.md` | none: the baseline the rest is checked against |
| 2 | `remove-legacy-mac-and-folders` | Delete the old look and the Mac shell, drop macOS from the app target, remove `Folder` from the schema (decks replaced folders on 2026-11-25; the phone store is already migrated), the `.lehit` share file carries a deck | Mac app removed; shared file format checked for compatibility |
| 3 | `restructure-packages` | `VocabKit` → `Packages/LehitKit` with `LehitCore` and `LehitDesign`; Swift 6 language mode in the package; folders moved to the target layout; `tools/` and `screen-map.txt` paths updated | none |
| 4 | `split-app-model` (one change per feature group: home and collection; packs and decks; cards and test; word, add word and camera; onboarding; settings and import) | `AppModel` becomes a small app environment (store, dictionary, settings, toasts) plus one model per feature; the `revision` re-fetch goes; logic from the app target moves into `LehitCore` with tests | none |
| 5 | `test-audit` | Every core test and UI state maps to a spec scenario; duplicates and leftovers removed; gaps from step 1 filled | none |
| 6 | Merge | `tools/check.sh --ui`; screenshots of every state on `main` and on the branch side by side; phone store backed up; install on Anna's iPhone; Anna's pass; pull request `migration/studio` → `main` | release of the migration |

Data safety: the SwiftData model keeps its names except the removed `Folder` entity, so the store on the phone opens as before. A backup of the phone store is taken before installing (as in `lehit/CLAUDE.md`).

While the migration runs, design edits go to `migration/studio` too, not to `main`. An urgent fix on `main` is merged into the branch the same day.

## Skills and specs coverage

| Need | Covered by | Gap and action |
|------|------------|----------------|
| Process per change | `spec` → `build` → `finish`, `spec-critic` | none |
| Migration programme for an existing repo | `onboard` part D moves only rules and agents | new skill `asta-studio-core:migrate` (audit → decisions → baseline specs → migration branch → changes → merge → record) |
| Baseline specs from existing docs | `spec` writes only new changes | step in `migrate` |
| Screenshots | `ios-preview` | should use the project's own screenshot command when `AGENTS.md` names one (Lehit's `tools/screens.sh`) |
| Checks and review | `checks-runner`, `code-reviewer` read `AGENTS.md` | works once step 0 writes `AGENTS.md` |
| Design rules | [`../design/rules.md`](../design/rules.md), `design-audit`, `design-critic` | Lehit links the retired skill; fixed in step 0 |
| CI for iOS on a self-hosted runner | nothing | runbook written in step 0; `ios-setup` scaffolds the workflow after the pilot proves it ([skill backlog](../feedback/skill-backlog.md)) |
| Implementation agent for Swift | Lehit's own `swift-implementer` | move to `asta-studio-ios` after the migration ([skill backlog](../feedback/skill-backlog.md)) |
| Dictionary checks | Lehit's `dictionary-checker` and `tools/dictionary/` | project-specific, stays |

## Findings

Not yet: filled in as the steps land.

## Recommendation

After the merge: ADR 0006 "iOS repository layout" (the target structure above as the studio default) and ADR 0007 "iOS CI on a self-hosted runner"; update `ios-setup` and [`../runbooks/new-ios-project.md`](../runbooks/new-ios-project.md); add the milestone to the project card; collect case-study material.

## Outcome

Not yet: the migration is in progress.
