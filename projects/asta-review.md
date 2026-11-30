# asta-review

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: draft

| Field | Value |
|-------|-------|
| Type | studio-tool |
| Platform | web |
| Status | live; first real client project not created yet |
| Repository | https://github.com/anna-astakhov/asta-review (private) |
| Live | https://review.annaastakhova.com (`workers.dev` address turned off in `v0.1.2`) |
| Client | — |
| Package | — |
| Started | 2026-11-28 |

## Goal

One review hub for every client project, so feedback stops getting lost in messengers and every approval has proof. Anna builds the [moodboard](../constitution/glossary.md#moodboard) and the [wireframe](../constitution/glossary.md#wireframe) in the hub instead of Figma; clients comment with pins and approve through a secret link, with no account. Follow-up of [ADR 0002](../decisions/0002-retire-web-kit.md).

## Where things live

- Spec: `openspec/changes/add-review-hub/` in the repo (proposal, direction, specs, design, tasks).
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
| 2026-11-30 | First release; then the custom domain | `v0.1.0`, `v0.1.1`, `v0.1.2` |

## Open questions

- Panel typeface: decided 2026-11-30, Google Sans (and Google Sans Code for colour values), see `src/styles/tokens.css` in the repo.
- Custom domain: decided, `review.annaastakhova.com`.

## Lessons for the studio

- None yet.

## Portfolio

- Case study: not planned.
