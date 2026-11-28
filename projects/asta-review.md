# asta-review

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

| Field | Value |
|-------|-------|
| Type | studio-tool |
| Platform | web |
| Status | active: specified, not built yet |
| Repository | https://github.com/anna-astakhov/asta-review (private) |
| Live | — (will start on `*.workers.dev`) |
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
- Stages: About, Moodboard, Wireframe. No design stage: after the design is applied, Anna sends the client the site link and the approval is recorded in the client repo.
- Wireframe blocks: one universal grey set, starting from the template's 15 blocks with studio-rule fixes; a stylish redesign of the set is a later change.
- Look: the template's PR #10 panel, polished to `design/rules.md` and `design/taste.md`.

## Milestones

| Date | Milestone | Record (approval revision, release tag, version) |
|------|-----------|--------------------------------------------------|
| 2026-11-28 | Spec agreed, repo created | `openspec/changes/add-review-hub` |

## Open questions

- Panel typeface: keep Google Sans Flex from PR #10 or switch to Inter Tight (studio default). Anna to confirm.
- Custom domain for the hub: Not yet documented.

## Lessons for the studio

- None yet.

## Portfolio

- Case study: not planned.
