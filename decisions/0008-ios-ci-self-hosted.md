# 0008: iOS checks run on Anna's Mac as a self-hosted GitHub runner

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: accepted

Date: 2026-12-01

## Context

Studio rule: never merge a pull request whose checks are red or missing. For a private repository on GitHub Free, macOS minutes count ten times against the 2,000 free minutes, which is about 200 real minutes a month. The newest Xcode also reaches GitHub's runners late. One full UI gate of [Lehit](../projects/lehit.md) takes 15–20 minutes. GitHub Free has no branch protection for private repositories, so "only green merges" is a process rule.

## Options considered

1. **A self-hosted runner on Anna's Mac.** It is free, uses the same Xcode and simulators Anna uses, and needs no secrets in GitHub. Checks run only while the Mac is awake, and they compete with local work for memory.
2. **GitHub-hosted macOS runners.** No upkeep, but the free minutes cover only a few full gates a month, and the Xcode version lags.
3. **No CI, local checks only.** Free, but nothing proves a pull request was checked.

## Decision

Option 1 is the studio default for iOS apps in private repositories:

- **Runner:** one runner per repository, named `anna-mac`, set up by [`runbooks/github-self-hosted-runner-mac.md`](../runbooks/github-self-hosted-runner-mac.md). It is attached only to private repositories.
- **Pull request checks:** the workflow runs the repository's changed-files gate (`tools/check.sh --changed`). In order, that is key-decision greps, core tests, the iOS build, then the UI states the change can break.
- **Simulators:** UI tests use one simulator. Two parallel clones on a 16 GB Mac timed out on long walks. A lock in the user's temp folder keeps a CI run and a local run off the same simulator.
- **Nightly:** a LaunchAgent runs the full gate at 03:00 on the default branch. It skips when nothing changed or the Mac is on battery.
- **Merge rule:** Claude merges only when the check is green. A failure that does not reproduce alone is rerun once and named in the report, never merged over.

## Consequences

- Good: no CI cost; checks match what Anna sees in Xcode.
- Bad: while the Mac sleeps a check stays "Queued", and a run dropped by sleep has to be rerun. A full UI gate makes the Mac slow for 15–20 minutes. Close idle simulators after a run, and avoid running a local UI gate at the same time.
- Follow-ups:
  - [`runbooks/new-ios-project.md`](../runbooks/new-ios-project.md) adds the runner and the gate.
  - `asta-studio-ios:ios-setup` sets up `checks.yml`.
