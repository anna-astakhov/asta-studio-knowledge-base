# New iOS project

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

When to use: starting a new iOS app. Skill: `asta-studio-ios:ios-setup` walks through these steps.

## 1. Idea in one page (Anna + Claude, 20 minutes)

- Problem, audience, the one core flow, what success looks like.
- This becomes the first project card in [`../projects/`](../projects/README.md) and the opening of the case study.

## 2. Create the Xcode project (Anna, 2 minutes)

Xcode → **File** → **New** → **Project…** → **iOS** → **App** → Next:
- Product Name: the app name; Team: Anna's team; Organization Identifier: not decided yet; Anna decides before the first App Store release (recommended `com.annaastakhova`, from her domain). Until then use it as a working value and remind her before the first TestFlight build. The first pilot, [Lehit](../projects/lehit.md), currently uses `com.astakhova`.
- Interface: **SwiftUI**; Language: **Swift**; Storage and tests: as agreed in step 1.
- Save it in `/Users/ann/Documents/Projects` (see [`../constitution/conventions.md`](../constitution/conventions.md#local-folders)), with **Create Git repository on my Mac** ticked.

Why Anna does this step: Xcode creates signing and project settings correctly in one minute; doing it by script is fragile.

## 3. Repository and studio setup (Claude)

- `.gitignore` for Xcode (`xcuserdata/`, `DerivedData/`, `.DS_Store`, `.swiftpm/`, `build/`) plus secrets and signing files (`.env*`, `GoogleService-Info.plist`, `*.p8`, `*.p12`, `*.mobileprovision`).
- `README.md`, `AGENTS.md` (commands: build, test, run in simulator) and `CLAUDE.md` pointing to `AGENTS.md`.
- `openspec init` with the studio schema `asta-studio` (done by `asta-studio-core:spec` on first use).
- `tools/check.sh` with the gate order (key-decision greps → core tests → iOS build → UI states; `--quick`, `--changed`, `--ui`), `.githooks/pre-commit` running `--quick`, and `.github/workflows/checks.yml` with `runs-on: [self-hosted, macOS]` running `--changed` ([ADR 0008](../decisions/0008-ios-ci-self-hosted.md)). Lehit's are the reference.
- First commit, then a private GitHub repo in Anna's account: with Anna's OK, Claude creates it with `gh repo create <name> --private --source . --remote origin` and pushes `main`.

## 4. First change

- The core flow as the first OpenSpec change: `asta-studio-core:explore` → `asta-studio-core:spec` → `asta-studio-core:build`.
- Start from the studio defaults: minimum iOS ([ADR 0003](../decisions/0003-ios-minimum-version.md)), architecture ([ADR 0004](../decisions/0004-ios-app-architecture.md)), persistence ([ADR 0005](../decisions/0005-ios-persistence.md)), library and mechanics ([ADR 0007](../decisions/0007-ios-library-and-mechanics.md)) while the mechanics are still open. A deviation is recorded in the app's own repo with its reason.

## 5. CI runner (Anna, 5 minutes)

Register the repo's runner: [`github-self-hosted-runner-mac.md`](github-self-hosted-runner-mac.md). Then the nightly full gate on the default branch.

## Done when

- [ ] The app builds and runs in the simulator from Claude's command line.
- [ ] Project card exists; first change proposed.
- [ ] A pull request shows a green `checks` run from `anna-mac`.
