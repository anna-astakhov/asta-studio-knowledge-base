# New web client project

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: draft

When to use: a client agreed to a website. Defaults (stack, hosting, what every site gets) are in [`../platforms/web/README.md`](../platforms/web/README.md).

## 1. Lead to scope (Anna + Claude, 20 minutes)

- Collect everything known about the client: messages, links, files, existing site.
- Claude drafts the brief and lists what is still unknown, marked `toConfirm`.
- Agree the scope (landing, business site, Shopify; see [`../studio/services.md`](../studio/services.md)) and what is out of scope.
- Skill: `asta-studio-web:client-kickoff`.

## 2. Accounts and ownership (Anna, 10 minutes)

- Decide who will own the domain, hosting, analytics and lead inbox. See [`../platforms/shared/accounts-and-ownership.md`](../platforms/shared/accounts-and-ownership.md).

## 3. Create the repository

- A new private repo `anna-astakhov/<client>-site` with an Astro project, `README.md`, `AGENTS.md` (pointing to the studio KB and plugins) and OpenSpec initialised with the `asta-studio` schema.
- Hosting connected (Cloudflare by default), so every branch gets a preview URL.
- Add a project card in [`../projects/`](../projects/README.md) from `_template.md`.

## 4. Client stages

- **In the review hub** (https://review.annaastakhova.com, [`asta-review`](../projects/asta-review.md)):
  - Anna creates the project (name, client language Ukrainian or English) and sends the client its secret link.
  - **About:** Anna fills the five sections from the brief; the client approves; `about.md` goes to the client repo.
  - **Moodboard:** up to four directions; the client picks one and approves; Claude copies it into the change's `direction.md`.
  - **Wireframe:** Claude drafts `wireframe.json` from the brief, Anna imports and edits it in the hub; the client comments and approves; the export (`wireframe.json`, `approval.md`) goes to the client repo.
- **On the site's preview link:** design → build, approved by the client and recorded in `docs/approvals.md`.
- See [`../studio/client-lifecycle.md`](../studio/client-lifecycle.md).
- Visible work goes through OpenSpec changes: `asta-studio-core:explore` → `spec` → `build` → `finish`.
- A change after an approval: `asta-studio-web:client-change`.

## 5. Release and launch

- Real values in place (no `toConfirm`), client domain connected, release tag `v1.0.0`.
- [`../platforms/web/launch-checklist.md`](../platforms/web/launch-checklist.md), skill `asta-studio-web:launch-check`.

## 6. Handoff and close

- [`client-handoff.md`](client-handoff.md), skill `asta-studio-web:handoff`.
- A lesson worth reusing across projects: `asta-studio-core:reflect` (to `feedback/` or `learning/`).

## Done when

- [ ] Project card shows the live URL, release tag and where the approvals are recorded.
- [ ] Handoff note sent.
