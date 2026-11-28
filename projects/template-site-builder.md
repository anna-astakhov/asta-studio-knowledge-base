# template-site-builder

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

| Field | Value |
|-------|-------|
| Type | studio-tool |
| Platform | web |
| Status | being retired: Anna decided on 2026-11-28 that the kit is no longer needed; new sites are built with Claude and the studio plugins. ADR and cleanup pending. |
| Repository | https://github.com/anna-astakhov/template-site-builder (private) |
| Live | — |
| Client | — |
| Package | Produces landing, business and Shopify projects |
| Started | 2026-10 |

## Goal

Anna's delivery kit for client websites: one template repository that generates Landing, Business (site + admin) and Shopify projects, with a built-in client review flow (moodboard, wireframe builder, pin comments, approval) and a Figma → code token pipeline.

## Where things live

All in the kit repository:
- `docs/status.md`: current state, settled decisions, what is next.
- `docs/new-project.md`: runbook from copy to handoff.
- `docs/adr/`: 18 ADRs (0001–0018).
- `AGENTS.md`: rules for agents; `.claude/agents/`: 8 Sonnet subagents.

## State (per the kit's status doc, 2026-11-10)

- Working: landings end to end (Project panel, moodboard, wireframe builder, comments, approval → PR, form, analytics + consent, legal pages, preview and production deploys, CI with Lighthouse and E2E).
- Not built: business admin/CMS, Shopify theme beyond a skeleton, brand generator, design pipeline automation, "draft from Claude" GitHub Action.
- Next planned: an end-to-end pilot on a real client copy.

## Lessons for the studio

- The kit already practises spec-first work with client approvals; the studio lifecycle in [`../studio/client-lifecycle.md`](../studio/client-lifecycle.md) is taken from it.
- Engineering concerns are collected in [`../investigations/2026-11-web-kit-engineering-review.md`](../investigations/2026-11-web-kit-engineering-review.md).

## Portfolio

- Case study: possible later ("how I built my own delivery kit"). Not planned yet.
