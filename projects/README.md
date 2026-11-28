# Project registry

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

Every project gets a one-page card: `<repo-name>.md`, created from [`_template.md`](_template.md). The card holds only what the studio needs across projects; everything else lives in the project repo.

| Project | Type | Platform | Status | Card |
|---------|------|----------|--------|------|
| template-site-builder | Studio tool (web delivery kit) | Web | Being retired (decided 2026-11-28, ADR pending) | [card](template-site-builder.md) |
| sukhovilova-site | Client site | Web | live | [card](sukhovilova-site.md) |
| mono-page | Own (personal holding page) | Web | live | [card](mono-page.md) |

Types: `client`, `own-product`, `studio-tool`, `learning`.
Statuses: `lead`, `active`, `live`, `care`, `paused`, `closed`.

## Adding a project

1. Copy `_template.md` to `<repo-name>.md` and fill it in; use `Not yet documented` for unknowns.
2. Add a row to the table above.

Not registered on purpose (Anna, 2026-11-28: not active): `nhpchk-cakes`, `portfolio`, `portfolio-from-template-2`, `task-tracker`.

## Open questions

- iOS apps already started: Not yet documented (onboarding topic 5).
