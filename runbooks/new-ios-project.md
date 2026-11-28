# New iOS project

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

When to use: starting a new iOS app. Skill: `asta-studio-ios:ios-setup` walks through these steps.

## 1. Idea in one page (Anna + Claude, 20 minutes)

- Problem, audience, the one core flow, what success looks like.
- This becomes the first project card in [`../projects/`](../projects/README.md) and the opening of the case study.

## 2. Create the Xcode project (Anna, 2 minutes)

Xcode → **File** → **New** → **Project…** → **iOS** → **App** → Next:
- Product Name: the app name; Team: Anna's team; Organization Identifier: not decided yet; Anna decides before the first App Store release (recommended `com.annaastakhova`, from her domain). Until then use it as a working value and remind her before the first TestFlight build.
- Interface: **SwiftUI**; Language: **Swift**; Storage and tests: as agreed in step 1.
- Save it in the projects folder, with **Create Git repository on my Mac** ticked.

Why Anna does this step: Xcode creates signing and project settings correctly in one minute; doing it by script is fragile.

## 3. Repository and studio setup (Claude)

- `.gitignore` for Xcode (`xcuserdata/`, `DerivedData/`, `.DS_Store`, `*.xcuserstate`).
- `README.md`, `AGENTS.md` (commands: build, test, run in simulator) and `CLAUDE.md` pointing to `AGENTS.md`.
- `openspec init` with the studio schema `asta-studio` (done by `asta-studio-core:spec` on first use).
- First commit, then a private GitHub repo in Anna's account (**Anna** creates it on github.com; Claude pushes).

## 4. First change

- The core flow as the first OpenSpec change: `asta-studio-core:explore` → `asta-studio-core:spec` → `asta-studio-core:build`.
- Open decisions from [`../platforms/ios/README.md`](../platforms/ios/README.md) (minimum iOS, architecture, persistence) are made here and recorded as ADRs.

## Done when

- [ ] The app builds and runs in the simulator from Claude's command line.
- [ ] Project card exists; first change proposed.
