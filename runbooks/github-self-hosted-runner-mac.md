# GitHub self-hosted runner on Anna's Mac

Owner: Anna Astakhova | Last reviewed: 2026-11-29 | Status: draft

When to use: an iOS repo needs checks on its pull requests, and they should run on Anna's Mac (same Xcode and simulators, no cost) instead of GitHub's paid macOS runners. First used for [Lehit](../projects/lehit.md) ([migration](../investigations/2026-11-lehit-studio-migration.md)). The repo's workflow uses `runs-on: [self-hosted, macOS]`.

Why a self-hosted runner: GitHub-hosted macOS minutes count ten times against the free 2,000 minutes of a private repo (about 200 real minutes a month), and the newest Xcode reaches them late. The cost: checks run only while the Mac is on and awake; until then a pull request shows its check as "Queued".

Safety: a runner runs the repo's code on this Mac. Attach it only to Anna's **private** repos, never to a public one (anyone could open a pull request that runs code here).

## 1. Register the runner (Anna, 5 minutes)

1. Open the repo's runner page: `https://github.com/anna-astakhov/<repo>/settings/actions/runners/new` (for Lehit: [lehit runners](https://github.com/anna-astakhov/lehit/settings/actions/runners/new)). The path by hand: repo → **Settings** → **Actions** → **Runners** → **New self-hosted runner**.
2. Choose **macOS** and architecture **ARM64**.
3. Open **Terminal**. Run the commands from the **Download** block one by one, in a new folder: GitHub suggests `mkdir actions-runner && cd actions-runner`; use `mkdir ~/actions-runner-<repo> && cd ~/actions-runner-<repo>` so each repo gets its own folder.
4. Run the `./config.sh --url … --token …` line from the **Configure** block. The token is on that page and is yours: paste it only into Terminal, never into a chat. Answer the questions:
   - the first question is the runner **group**, not the name: press Return (typing a name there stops the setup; just run `./config.sh …` again);
   - name: `anna-mac` and press Return;
   - additional labels: press Return (the default labels `self-hosted`, `macOS`, `ARM64` are what the workflow asks for);
   - work folder: press Return.
5. Instead of `./run.sh`, install it as a service so it starts every time you log in:

   ```bash
   ./svc.sh install
   ```

   ```bash
   ./svc.sh start
   ```

6. Back on the **Runners** page (repo → Settings → Actions → Runners) the runner `anna-mac` shows **Idle**.

## 2. Keep the Mac reachable (Anna, 1 minute)

**System Settings** → **Battery** → **Options…** → turn on **Prevent automatic sleeping on power adapter when the display is off**. On battery the checks still run while the Mac is awake.

## 3. First check (Claude)

Open or update a pull request; its **Checks** tab shows the `checks` workflow running on `anna-mac`. If it stays "Queued", the runner is offline: in the runner folder run `./svc.sh status`.

## Things that differ under the runner

- The runner is a service: its `TMPDIR` is not the one a terminal has. A lock that keeps UI test runs from sharing one simulator must live in the user's own temp folder, `$(getconf DARWIN_USER_TEMP_DIR)`, not in `$TMPDIR` (Lehit, 2026-11-30: a CI run and a local run ran UI tests on one simulator at once).
- A UI run from CI and one from a chat compete for memory; with swap nearly full both slow down and time out. Let the pull request's check be the one that runs, and stop a local duplicate.

## Remove a runner

In its folder: `./svc.sh stop`, `./svc.sh uninstall`, then `./config.sh remove --token <token>` with the token from the repo's **Runners** page (… → **Remove**).

## Done when

- [ ] The runner shows **Idle** on the repo's Runners page.
- [ ] A pull request shows a finished `checks` run from `anna-mac`.
