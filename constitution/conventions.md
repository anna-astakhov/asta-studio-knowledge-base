# Conventions

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: draft

## Naming

- Repositories: lowercase kebab-case. Studio repos start with `asta-studio-`. Client web repos: short client slug plus type, e.g. `acme-landing`. iOS apps: the app name, e.g. `tiny-habits-ios`.
- Files and folders: lowercase kebab-case. Templates start with `_`.

## Local folders

- Every project lives in `/Users/ann/Documents/Projects/<repo>` on Anna's Mac, one clone per repository (Anna, 2026-11-29). Claude works in that same clone, so Anna's IDE and `git status` show the branch Claude is on. No second clones elsewhere (for example in `PycharmProjects`).
- Extra git worktrees for parallel work sit next to it: `/Users/ann/Documents/Projects/<repo>-<name>`.

## Git and GitHub

- Code repos: work on a branch, open a pull request, merge when checks are green. `main` is always deployable.
- This KB: small fact fixes may go straight to `main`; new docs and decisions go through a pull request.
- Commits: [Conventional Commits](https://www.conventionalcommits.org/) with lowercase subjects: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- Never commit secrets or `.env` files. Never force-push `main`.
- Releases are git tags with semantic versions: `v1.0.0`, `v1.0.1` for fixes, `v1.1.0` for new features.
- **Cadence for rounds of edits** (Anna, 2026-11-30), because there are always many edits:
  - **Commit after every finished edit**, locally: cheap, and each one is a point to go back to.
  - **Push once per round**, not per edit. A round is one screen or one topic (for example "the first screen", "the stage panel"). Claude says "round closed" and pushes; the push is the backup.
  - **Deploy at milestones only, with a release tag** (`v0.2.0`), when a set of rounds is ready for clients. Not every round goes to production.

## Versions

- Plugins in `asta-studio-ai-plugins` use semantic versions. Any change that should reach Anna's machine bumps the version in `plugin.json` and the marketplace entry.
- iOS apps: marketing version `1.2.0`, build number increases with every upload.

## Documentation

- English. Short sentences, paths in backticks, exact menu paths for UI steps.
- Doc header on every KB doc: `Owner | Last reviewed | Status`.
- Each project repo has `README.md` (for people) and `AGENTS.md` (for agents; `CLAUDE.md` points to it).
- Decisions: ADRs in MADR style, never edited after acceptance; supersede with a new one.

## Specs

- OpenSpec with the studio schema `asta-studio` (proposal → direction → specs → design → tasks).
- Requirements use SHALL/MUST and scenarios use WHEN/THEN, in English.
