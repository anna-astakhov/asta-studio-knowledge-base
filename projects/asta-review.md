# asta-review

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

| Field | Value |
|-------|-------|
| Type | studio-tool |
| Platform | web |
| Status | live: first client project (Наталія Суховілова) approved through all three stages |
| Repository | https://github.com/anna-astakhov/asta-review (private) |
| Live | https://review.annaastakhova.com (owner area `/admin` behind Cloudflare Access; clients open `/p/…` secret links; `workers.dev` address turned off in `v0.1.2`) |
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

- Specs: `openspec/specs/` in the repo; the first change archived in `openspec/changes/archive/2026-12-01-add-review-hub/` (proposal, direction, design, tasks).
- Reference: the archived [`template-site-builder`](template-site-builder.md) review module (PR #10 for the last panel design); screenshots in the repo's `docs/reference/`.

## Key decisions (2026-11-28, with Anna)

- One hub for all clients (not a copy inside each site). Stack: Astro on Cloudflare Workers, D1, R2; owner signs in with Google through Cloudflare Access.
- Stages: About (five sections, approved by the client like the others; added 2026-11-30), Moodboard, Wireframe. No design stage: after the design is applied, Anna sends the client the site link and the approval is recorded in the client repo.
- Wireframe blocks: one universal grey set, starting from the template's 15 blocks with studio-rule fixes; a stylish redesign of the set is a later change.
- Look: the template's PR #10 panel, polished to `design/rules.md` and `design/taste.md`.

## Milestones

| Date | Milestone | Record (approval revision, release tag, version) |
|------|-----------|--------------------------------------------------|
| 2026-11-28 | Spec agreed, repo created | `openspec/changes/add-review-hub` |
| 2026-11-30 | Live on workers.dev with the design-audit fixes; release workflow added | `v0.1.0` |
| 2026-11-30 | Own address review.annaastakhova.com; workers.dev turned off | `v0.1.1`, `v0.1.2` |
| 2026-12-01 | Comment mode, drag to swap in the moodboard, project icon; first client project approved; change archived | `v0.1.3`, PR anna-astakhov/asta-review#4 |

## Open questions

- Panel typeface: decided 2026-11-30, Google Sans (and Google Sans Code for colour values), see `src/styles/tokens.css` in the repo.
- Custom domain: decided, `review.annaastakhova.com`.
- Stylish redesign of the wireframe block set: a later change.

## Lessons for the studio

- None yet.

## Portfolio

- Case study: not planned.
