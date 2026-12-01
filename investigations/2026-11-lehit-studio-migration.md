# Lehit studio migration

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: closed

Time box: the audit and plan took one session (2026-11-29). The migration runs as a series of OpenSpec changes on one branch; this page tracks it until the merge into `main`, then the lasting facts move to ADRs and the project card.

## Question

How do we rebuild [Lehit](../projects/lehit.md), built before the studio setup, so that its structure and architecture are simple, follow Apple's guidelines and the studio approach ([ADR 0001](../decisions/0001-studio-sdd-setup.md), [0004](../decisions/0004-ios-app-architecture.md), [0005](../decisions/0005-ios-persistence.md)), without losing Anna's words, and so that its mechanics stay cheap to change while the app is in development?

## Observations (audit of `main` at `417fbf1`)

What is sound and stays:

- `VocabKit` core: SwiftData model that already follows the CloudKit rules, append-only `ReviewLog` as the FSRS source of truth, FSRS through `swift-fsrs` pinned to a commit, the dictionary lookup and card builder, `InputLimits` for everything from outside. 27 test files, 290 `@Test`s, about 40 s.
- Inbox pattern: extensions never import SwiftData (checked by a script).
- Local gate `tools/check.sh` (key-decision greps → core tests → builds → UI states), `--changed` picks UI states from `tools/screen-map.txt`, nightly full run on Anna's Mac.
- Launch arguments open any of 79 states (`-LehitScreen`); UI tests check each state's texts, VoiceOver labels and 44 pt tap targets.
- Privacy manifests, no secrets, design tokens and `SmoothRect` corners enforced by checks.

What needs work:

| # | Problem | Why it matters |
|---|---------|----------------|
| 1 | Two UIs in one target: the old look (`Lehit/Screens`, `Lehit/Mac`, 26 files under `#if os(macOS)`) and the iPhone shell (`Lehit/Shell`) | Every core change must keep both building; the old UI keeps the retired `Folder` model alive |
| 2 | `AppModel` does everything (store, packs, onboarding, toasts, debug, demo) and screens re-fetch the store on every render through a `revision` counter (70 calls from views, no `@Query`) | Hard to read, slow on large collections, logic hides in the app target |
| 3 | Mechanics are woven into the user's data: `Word` has relationships to `Pack` and `Deck`, and the learning state (`knownInCards`, `ladderLevel`) sits in `Review` | Changing a pack, deck or learning rule changes the schema that holds the words, so every experiment risks the data that must never be lost |
| 4 | Mechanics are not separated from each other or from the core: packs, decks, ladder, daily goal and onboarding live side by side in one module and in `AppModel` extensions | Changing one mechanic touches files of others; there is no single place to replace or delete one |
| 5 | Logic in the app target has no unit tests (`AppModel+Packs`, `AppModel+Onboarding`, `TestModel`, photo scan decisions); many core tests check internal steps of mechanics | Only slow UI tests notice breakage; detailed tests of a mechanic must be rewritten each time it changes |
| 6 | `VocabKit` builds in Swift 5 language mode while the app is Swift 6 | ADR 0004 says Swift 6; data races are not checked in the core |
| 7 | The design system lives in `Shared/` and joins targets by folder membership; system controls, tokens and the custom objects (card, pack, deck, machine) are mixed | The fixed part (Apple controls, tokens) and the changing part (objects) are not told apart |
| 8 | Retired `Folder` model, folder-to-deck migration and the `.lehit` folder file are still in the schema and tests | Dead code in the one place that is hard to change after release |
| 9 | Project rules are a 38 KB `CLAUDE.md` in Ukrainian; behaviour lives in `docs/flows/*.md`; no OpenSpec; commits are plain sentences; it links to a design-rules skill that no longer exists (`anna-design-rules`, now [`../design/rules.md`](../design/rules.md) + `design-audit`) | The studio skills (`spec`, `build`, `checks-runner`, `code-reviewer`) cannot read the project the way they expect |
| 10 | No CI on GitHub; project agents duplicate studio agents (`test-runner` = `checks-runner`, `rules-reviewer` = `code-reviewer`) | A pull request has no status to merge on; two versions of an agent drift |

## Decisions (Anna, 2026-11-29)

1. **Rebuild in place, on one migration branch.** All migration changes land on `migration/studio`; it merges into `main` once, after the full check, a screenshot comparison of every state and Anna's own pass on the iPhone. `main` stays what is on the phone until then.
2. **Structure and module boundaries matter more than the number of tests.** Each test guards a spec scenario; tests of deleted code and duplicates go.
3. **The old Mac UI is deleted.** Mac comes back later, built on the new shell. The app target is iOS only for now.
4. **Lehit moves fully to the studio workflow:** English `AGENTS.md` (`CLAUDE.md` points to it), OpenSpec specs replace `docs/flows/`, Conventional Commits, changes through pull requests.
5. **CI runs on Anna's Mac as a GitHub self-hosted runner:** free, and the same Xcode 27 as local builds. The cost: the Mac must be on for a pull request to get its checks.
6. **The app is in development and almost everything may change.** Fixed: the idea of the app, and Apple's system design (HIG, system controls, SF Symbols, glass) for the basic elements. Expected to change: packs, decks and the collection, learning (cards, daily test, ladder, daily goal), onboarding, and the custom objects (card, pack, deck, machine).
7. **Words and progress are always kept; mechanic state may reset.** The user's words, their sentences and the history of answers survive every change. Packs, decks and onboarding progress may be reset when their mechanic changes, with no migration code (the app is not released yet).
8. **Mechanics change after the new structure.** The migration builds the frame and moves today's mechanics into it as they are; new mechanics are built on the new structure, each as its own change.

## Architecture: a stable library, changeable mechanics

The app has two kinds of code, kept apart so that changing a mechanic never touches the user's words:

- **Library (stable, precious):** words, senses, contexts (sentences, sources, photos), the append-only progress log, the dictionary and card building, capture from outside, the app clock and settings. Strict specs and thorough tests. Its schema changes only through a versioned migration.
- **Mechanics (changeable, resettable):** packs, decks and the collection, learning (cards, test, ladder, daily goal, FSRS scheduling on top of the log), onboarding. Each is a module of its own with a short spec and a few behaviour tests. Its stored state may be dropped when it changes.

Rules:

1. Mechanics depend on the library, never the other way round. One mechanic uses another only through a dependency declared in `Package.swift`, so a new link between them is visible and deliberate.
2. Mechanics refer to words by ID, not through SwiftData relationships. Changing or removing a mechanic never changes the `Word` schema.
3. Two stores in one SwiftData container: **library** (the words and the log) and **play** (mechanic state). "Reset a mechanic" means clearing its models in the play store; the library store is never touched. Both stay CloudKit-compatible ([ADR 0005](../decisions/0005-ios-persistence.md)). Simplest version considered: one store with ID references and a delete step per change; two stores were chosen because a reset can then never reach the words by mistake.
4. Progress is recorded as events in the log (a word, a moment, an answer and what kind of exercise it was), not as fields a mechanic owns. A new learning mechanic reads the same log; FSRS state and ladder steps are derived from it.
5. Views hold no logic. A feature model is thin: it reads through the library and its mechanic and keeps no copy of the store.
6. Design is in two layers. **System layer, fixed:** Apple controls with glass, SF Symbols, tokens, and the few shared components on top. **Objects layer, changing:** card, pack, deck and machine. Each object takes one plain value describing its look, has every state in the objects gallery, and holds no logic, so redrawing an object changes no behaviour.

## Target structure

```
lehit/
├─ AGENTS.md  CLAUDE.md (→ AGENTS.md)  README.md
├─ openspec/                  config.yaml, schemas/asta-studio/, specs/<capability>/, changes/
├─ Lehit.xcodeproj
├─ App/                       the iOS app target
│  ├─ LehitApp.swift          opens the two stores, builds the app environment
│  ├─ Shell/                  tab bar, "+", routing, toasts
│  ├─ Features/<Feature>/     <Feature>View.swift + <Feature>Model.swift
│  ├─ Services/               Apple frameworks: speech, notifications, camera and Vision, motion
│  ├─ Debug/                  launch arguments, demo data, debug panel, "reset mechanics" (DEBUG only)
│  └─ Resources/              assets, dictionary, sounds, Info.plist, PrivacyInfo
├─ Extensions/Action/  Extensions/Safari/
├─ Packages/LehitKit/
│  ├─ Sources/
│  │  ├─ LehitLibrary/        words, senses, contexts, progress log, dictionary, card building, capture, clock, settings
│  │  ├─ LehitPacks/          mechanic: packs, daily pack, secret cards
│  │  ├─ LehitDecks/          mechanic: decks, collection order, suggestions
│  │  ├─ LehitLearning/       mechanic: cards, daily test, ladder, daily goal, FSRS on the log
│  │  ├─ LehitOnboarding/     mechanic: onboarding steps, game, intro pack
│  │  └─ LehitDesign/         system layer (tokens, components) + objects layer (card, pack, deck, machine), galleries
│  └─ Tests/                  one test target per source target
├─ UITests/
├─ tools/                     check.sh, screens.sh, affected.sh, nightly.sh, dictionary/
├─ docs/                      open-questions.md, accessibility.md, decisions/ (project-only ADRs)
└─ .github/workflows/checks.yml   on the self-hosted runner
```

Features in the app: Home, Collection, Packs, Decks, Word, AddWord, Camera, Import, Cards, Test, Onboarding, Settings. A feature that belongs to a mechanic lives and dies with it.

## Specs and tests for code that changes

- **Library specs** are complete: every requirement with its states and scenarios, and a unit test per scenario (data safety, relaunch, dictionary, capture, migration of the library store).
- **Mechanic specs** describe the rules as they are today in short requirements. Each spec opens with "Mechanic: expected to change". Changing a mechanic is an OpenSpec change with MODIFIED or REMOVED requirements, usually after `asta-studio-core:explore`.
- **Mechanic tests** check behaviour at the module's edge (given these words and this log, the daily pack holds X), never internal steps, so rewriting a mechanic's insides keeps its tests. When a mechanic is replaced, its tests go with it.
- **UI tests:** one state per screen and per user-visible state of the specs, each with the accessibility audit (VoiceOver labels, 44 pt). Detailed text claims only for library flows; mechanic screens rely on screenshots and Anna's review, since they will be redrawn.
- **Objects:** no logic tests; every state in the objects gallery, checked by screenshots.

## Migration plan

Each step is one OpenSpec change on its own `change/<name>` branch, with a pull request into `migration/studio`. The app works after every step, and the checks pass before its pull request merges. Mechanics move as they are: the migration changes where code lives and what it depends on, not how a mechanic plays.

| Step | Change | What happens | Behaviour change |
|------|--------|--------------|------------------|
| 0 | `adopt-studio-workflow` | English `AGENTS.md` with the key decisions, the library/mechanics rules and commands; `CLAUDE.md` → `AGENTS.md`; OpenSpec with the `asta-studio` schema; retire `test-runner` and `rules-reviewer` (keep `dictionary-checker`, `swift-implementer`); fix the design-rules link; self-hosted runner and `checks.yml` (key-decision checks, core tests, iOS build, `--changed` UI states); `main` and `migration/studio` protected | none (`skip_specs`) |
| 1 | `baseline-specs` | `docs/flows/*.md` become `openspec/specs/<capability>/spec.md`: complete for the library, short and marked "expected to change" for mechanics; each scenario names its test or is marked untested; `docs/flows/` removed | none: the baseline the rest is checked against |
| 2 | `remove-legacy-mac-and-folders` | Delete the old look and the Mac shell, drop macOS from the app target, remove `Folder` (decks replaced folders on 2026-11-25), the `.lehit` share file carries a deck | Mac app removed |
| 3 | `restructure-packages` | `VocabKit` → `Packages/LehitKit` with the six targets above; Swift 6 language mode; folders moved to the target layout; `tools/` and `screen-map.txt` updated | none |
| 4 | `split-library-and-play` | The library store and the play store; `Word` loses its pack and deck relationships (mechanics keep word IDs); learning state moves out of `Review` into the log and the learning module; a versioned migration of the library store; Anna's words, sentences and answer history carried over, packs and decks carried over if it is cheap, otherwise reset | packs and decks on Anna's phone may reset once |
| 5 | `split-app-model` (one change per group: shell and home; packs; decks and collection; learning; word, add word, camera and import; onboarding and settings) | `AppModel` becomes a small app environment (stores, dictionary, settings, toasts) plus one model per feature; the `revision` re-fetch goes; logic from the app target moves into its module with edge tests | none |
| 6 | `test-audit` | Tests follow the rules above: library scenarios fully covered, mechanic tests at the edge only, UI states one per spec state; duplicates and internal-step tests removed | none |
| 7 | Merge | `tools/check.sh --ui`; screenshots of every state on `main` and on the branch side by side; phone store backed up; install on Anna's iPhone; Anna's pass; pull request `migration/studio` → `main` | release of the migration |

After the merge, new mechanics start: each one is `explore` → `spec` → `build` on the new structure.

Data safety: steps 0–3 and 5–6 do not change stored data. Step 4 is the only one that does; its migration is tested on a copy of Anna's phone store before it is installed, and a backup is taken first (as in `lehit/CLAUDE.md`).

While the migration runs, design edits go to `migration/studio`, not to `main`. An urgent fix on `main` is merged into the branch the same day.

## Progress

| Step | Status | Record |
|------|--------|--------|
| 0 `adopt-studio-workflow` | done 2026-11-29 | lehit PR #2 into `migration/studio`; self-hosted runner `anna-mac` registered, PR checks take about 30 s; nightly run now watches `migration/studio` |
| 1 `baseline-specs` | done 2026-11-30 | lehit PR #3: 14 specs in `openspec/specs/` (9 library, 5 mechanics), every scenario names its test or `untested`; docs in English; `docs/flows/` removed. Also PR #4: `.gitignore` by Xcode and Swift practice |
| 2 `remove-legacy-mac-and-folders` | done 2026-11-30 | lehit PR #5: iOS only; Folder model removed with a fixture-store test; old folder files open as packs; about 1,300 lines of design-system code only the old screens used removed; catalogue pictures from the simulator (`tools/design-snapshots.sh`); full UI gate green (79 states, 17 min) |
| 3a `restructure-packages` | done 2026-11-30 | lehit PR #6: `Packages/LehitKit` (module `LehitCore`, Swift 6 mode: no code changes needed), `App/` by feature, `Extensions/`, `UITests/` |
| 3b `design-module` | done 2026-11-30 | lehit PR #7: `Packages/LehitDesign`, a separate iOS-only package (the core tests stay on the Mac); about 190 public declarations; 22 unused icons removed |
| 4 `split-library-and-play` | done 2026-11-30 | lehit PR #8: library and play stores in one container; packs and decks refer to words by ID; one-time copy move of the old store, kept as a backup; checked on the 2026-11-30 fixture, copies of two phone backups (local only) and live in the simulator |
| 4+ `mechanic-modules` | done 2026-11-30 | lehit PR #9: `LehitCore`, `LehitCollection`, `LehitLearning`, `LehitOnboarding`, `LehitStore` in one product; dependencies point down; shared members `package`, nothing new public |
| 5 `split-app-model` | done 2026-11-30 | lehit PR #10: `AppModel` shared, plus `CollectionModel`, `LearningModel`, `OnboardingModel` beside their screens; a main-thread freeze on Start over (reminders over XPC) fixed |
| 6 `test-audit` | done 2026-12-01 | lehit PR #11: library scenarios covered, device-only scenarios listed in `docs/testing-plan.md`; every UI walk runs with still objects |
| 7 Merge | done 2026-12-01 | lehit PR #12 (machine sounds load lazily: the first onboarding screen froze on the audio server), PR #13 `migration/studio` → `main`; full UI gate green on one simulator (19 tests); phone store backed up, installed on Anna's iPhone: 7/7 words, 19/19 senses, 7/7 contexts moved, old store kept as a backup; Anna's pass OK; nightly gate now on `main` |
| after 4 | mechanic modules | packs, decks, learning, onboarding as their own targets: possible only once step 4 removes the `Word`–`Pack`/`Deck` relationships |

## Skills and specs coverage

| Need | Covered by | Gap and action |
|------|------------|----------------|
| Process per change | `spec` → `build` → `finish`, `spec-critic` | none |
| Trying new mechanics before specs | `explore` | none: each new mechanic starts there after the merge |
| Migration programme for an existing repo | `onboard` part D moves only rules and agents | new skill `asta-studio-core:migrate`, including the stable/changeable split for apps in development |
| Baseline specs from existing docs | `spec` writes only new changes | step in `migrate` |
| Screenshots | `ios-preview` | uses the project's own screenshot command when `AGENTS.md` names one (Lehit's `tools/screens.sh`) |
| Checks and review | `checks-runner`, `code-reviewer` read `AGENTS.md` | works once step 0 writes `AGENTS.md` |
| Design rules | [`../design/rules.md`](../design/rules.md), `design-audit`, `design-critic` | Lehit links the retired skill; fixed in step 0 |
| CI for iOS on a self-hosted runner | nothing | runbook written in step 0; `ios-setup` scaffolds it after the pilot proves it ([skill backlog](../feedback/skill-backlog.md)) |
| Implementation agent for Swift | Lehit's own `swift-implementer` | move to `asta-studio-ios` after the migration ([skill backlog](../feedback/skill-backlog.md)) |
| Dictionary checks | Lehit's `dictionary-checker` and `tools/dictionary/` | project-specific, stays |

## Findings

- Step 0: GitHub Free has no branch protection for private repositories, so "merge only when green" is a process rule. A workflow's manual "Run workflow" button appears only once the file is on the default branch. The runner's first configure question is the runner group, not the name: press Return there (runbook updated).
- Step 1: all of Anna's projects live in `/Users/ann/Documents/Projects`, one clone each, so her IDE shows the branch Claude works on (`constitution/conventions.md`). Two Claude sessions on one folder and branch committed each other's work and added the same open questions twice: one session per change branch.
- Step 2: the CI runner (a service) has another `TMPDIR` than a terminal, so the UI-run lock must use the user's temp folder (runbook updated). The PR check covers the whole PR, so a docs-only last commit re-runs the full UI gate: archive the OpenSpec change together with the last fixes.
- Step 3a: the core built in Swift 6 language mode with no changes. A UI walk that waited for an animating screen to go idle timed out under memory pressure (also on `main` before the migration); walks run with still objects (`-LehitStill`), and `check.sh` names failing UI tests.
- Step 3b: after the move, four key-decision greps still searched `Shared/` and passed because the folder was gone; a check must fail when the folder it checks is missing (`check.sh` now stops). CI on a self-hosted runner breaks when the Mac sleeps or the runner drops: rerun, and keep the Mac awake on power during a run.
- Step 7: two parallel simulator clones on a 16 GB Mac made the long UI walks time out (Start over 168 s on a clone, 50 s alone); the gate now always runs on one simulator. A free Apple ID's signing profile lasts 7 days and Xcode renews it only with the Apple ID added in Xcode → Settings → Accounts; an expired profile blocks installs. Right after the merge Anna asked for test profiles (Mine / Half a year / Newcomer, PRs #15–16): with 300 words and 17k answers, reading each word's log per redraw cost about 1.6 s; the log is now read once per change.
- Step 4: tests passed while the app never ran the move: `URL.path()` percent-encodes the space in "Application Support", so file checks failed only on a device; test with a space in the path. A store move must be interruption-safe (work folder, the completeness marker moved last) and must never open the original. Replacing relationships with IDs turned per-card lookups into fetches; a UI walk timing out was the first sign. A script with an empty simulator path reached the Mac's own `/Library/Application Support`: guard every path variable before `cd`/`rm`.

## Recommendation

After the merge: ADR 0006 "iOS app layout: a stable library and changeable mechanics" (the architecture and target structure above as the studio default for apps in development), ADR 0007 "iOS CI on a self-hosted runner"; update `ios-setup` and [`../runbooks/new-ios-project.md`](../runbooks/new-ios-project.md); add the milestone to the project card; collect case-study material.

## Outcome

Done 2026-12-01: merged into `main` and running on Anna's iPhone with her words intact. Recommendation done 2026-12-01: [ADR 0007](../decisions/0007-ios-library-and-mechanics.md) (library and mechanics; 0006 was taken), [ADR 0008](../decisions/0008-ios-ci-self-hosted.md) (CI), the new-iOS-project runbook and `ios-setup`, the project card milestone; case-study notes in the lehit repo (`docs/case-study-notes.md`).
