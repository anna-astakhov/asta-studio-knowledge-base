# sukhovilova-site

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

| Field | Value |
|-------|-------|
| Type | client |
| Platform | web |
| Status | live |
| Repository | https://github.com/anna-astakhov/sukhovilova-site (private, default branch `master`) |
| Live | https://www.sukhovilova.com |
| Client | Natalia Sukhovilova |
| Package | landing (one-page business-card site) |
| Started | 2026-09 |

## Goal

A one-page business-card site for the client, moved from Framer to custom code so Anna owns and controls it.

## Where things live

- Stack: Vite + React 19, no router, no CSS framework; one stylesheet `src/index.css`. Not built on the web kit.
- Hosting: Netlify, builds `master` on every push (`netlify.toml`).
- Working docs: `docs/README.md`, release checklist `docs/release.md`, log `docs/log.md`. Design reference: `docs/design-reference.html`.
- Visual feedback: comments-harness is installed (`npm run harness:*`).

## Milestones

| Date | Milestone | Record (approval revision, release tag, version) |
|------|-----------|--------------------------------------------------|
| 2026-09-24 | Moved from Framer to Vite + React | repo history |
| Not yet documented | Launched on sukhovilova.com | — |

## Lessons for the studio

- None yet.

## Portfolio

- Case study: Not yet documented.

## Open questions

- Launch date, and whether the "nice to have" items in `docs/release.md` (HTML prerender, woff2 fonts) are still planned.
