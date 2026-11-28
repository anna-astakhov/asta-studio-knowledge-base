# New web client project

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

When to use: a client agreed to a website. This runbook wraps the web kit's own runbook (`docs/new-project.md` in the kit and every copy), which has the exact kit steps. Do not duplicate those here.

## 1. Lead to scope (Anna + Claude, 20 minutes)

- Collect everything known about the client: messages, links, files, existing site.
- Claude drafts the brief and lists what is still unknown, marked `toConfirm`.
- Choose the package (landing, business, Shopify; see [`../studio/services.md`](../studio/services.md)) and agree what is out of scope.
- Skill: `asta-studio-web:client-kickoff`.

## 2. Accounts and ownership (Anna, 10 minutes)

- Decide who will own the domain, hosting, analytics and lead inbox. See [`../platforms/shared/accounts-and-ownership.md`](../platforms/shared/accounts-and-ownership.md).

## 3. Create the project from the kit

- Follow the kit's runbook sections 1–4: create the repository from the template, add secrets, brief and setup, review preview.
- Add a project card in [`../projects/`](../projects/README.md) from `_template.md`.

## 4. Client stages

- Moodboard → wireframe → design → build, each with the client's approval in the review module. See [`../studio/client-lifecycle.md`](../studio/client-lifecycle.md).
- A change after an approval: `asta-studio-web:client-change`.

## 5. Release and launch

- Kit runbook sections 6–8 (real values, domain, release tag).
- [`../platforms/web/launch-checklist.md`](../platforms/web/launch-checklist.md), skill `asta-studio-web:launch-check`.

## 6. Handoff and close

- [`client-handoff.md`](client-handoff.md), skill `asta-studio-web:handoff`.
- Anything that broke or could be reused goes to [`../feedback/kit-backlog.md`](../feedback/kit-backlog.md) (`asta-studio-web:promote-to-kit`).

## Done when

- [ ] Project card shows the live URL, release tag and approved setup revision.
- [ ] Handoff note sent; kit backlog updated.
