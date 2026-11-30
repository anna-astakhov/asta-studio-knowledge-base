# asta-review

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: draft

| Field | Value |
|-------|-------|
| Type | studio-tool |
| Platform | web |
| Status | live: built and deployed; no real client project in it yet |
| Repository | https://github.com/anna-astakhov/asta-review (private) |
| Live | https://asta-review.zhmenka.workers.dev (owner area `/admin` behind Cloudflare Access; clients open `/p/…` secret links) |
| Client | — |
| Package | — |
| Started | 2026-11-28 |

## Goal

One review hub for every client project, so feedback stops getting lost in messengers and every approval has proof. Anna builds the [moodboard](../constitution/glossary.md#moodboard) and the [wireframe](../constitution/glossary.md#wireframe) in the hub instead of Figma; clients comment with pins and approve through a secret link, with no account. Follow-up of [ADR 0002](../decisions/0002-retire-web-kit.md).

## What it does

- Anna creates a project per client and sends the client a secret link (no client account).
- About page, moodboard (reference images in R2) and wireframe (one universal grey block set, pages, drag and drop; Claude's draft imports as `wireframe.json`, schema at `/wireframe.schema.json`).
- Clients pin comments and approve a stage; each approval freezes a snapshot with a fingerprint and goes into the history.
- The approved wireframe exports as `wireframe.json` and `approval.md` for Claude to commit to the client repo.

## Stack

Astro 7 (server output) on Cloudflare Workers, D1 (database), R2 (images), Cloudflare Access for the owner area, Tailwind with the studio tokens, Lucide icons. Releases: a `v*` tag runs the GitHub `Release` workflow (checks, D1 migrations, deploy). Runbook: `docs/setup.md` in the repo.

## Where things live

- Spec: `openspec/changes/add-review-hub/` in the repo (proposal, direction, specs, design, tasks).
- Reference: the archived [`template-site-builder`](template-site-builder.md) review module (PR #10 for the last panel design); screenshots in the repo's `docs/reference/`.

## Key decisions (2026-11-28, with Anna)

- One hub for all clients (not a copy inside each site). Stack: Astro on Cloudflare Workers, D1, R2; owner signs in with Google through Cloudflare Access.
- Stages: About, Moodboard, Wireframe. No design stage: after the design is applied, Anna sends the client the site link and the approval is recorded in the client repo.
- Wireframe blocks: one universal grey set, starting from the template's 15 blocks with studio-rule fixes; a stylish redesign of the set is a later change.
- Look: the template's PR #10 panel, polished to `design/rules.md` and `design/taste.md`.

## Milestones

| Date | Milestone | Record (approval revision, release tag, version) |
|------|-----------|--------------------------------------------------|
| 2026-11-28 | Spec agreed, repo created | `openspec/changes/add-review-hub` |
| 2026-11-30 | Live on workers.dev with the design-audit fixes; release workflow added | `openspec/changes/add-review-hub` tasks 9.1 to 9.3 |

## Open questions

- Google login: Access still uses the Cloudflare account login. Switching to Google needs 2-Step Verification on Anna's Google account first (repo `docs/setup.md`, step 6).
- Releases from GitHub: Anna creates the Cloudflare API token and adds the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets (repo `docs/setup.md`, step 9). Until then deploys run from Anna's computer.
- First real project: create it with Anna and run a client through moodboard and wireframe approval.
- Panel and block redesign: in progress on the repo branch `change/add-review-hub`.
- Custom domain for the hub: Not yet documented.

## Lessons for the studio

- None yet.

## Portfolio

- Case study: not planned.
