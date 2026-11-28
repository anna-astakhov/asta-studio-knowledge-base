# Web

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

Client websites are built from the web delivery kit, [`template-site-builder`](../../projects/template-site-builder.md). The kit's own docs (`docs/status.md`, `docs/new-project.md`, `docs/adr/`) are the source of truth for how the kit works; this page only summarises it for studio-level decisions.

## Current kit (as of 2026-11-10, per the kit's status doc)

| Area | Choice |
|------|--------|
| Framework | Astro 7, TypeScript strict, Tailwind v4 |
| Hosting | Cloudflare Workers (Netlify optional) |
| Presets | `landing` (working), `business` (admin/CMS deferred), `shopify` (skeleton) |
| Client review | Built into each site at `/review`: moodboard, wireframe builder, pin comments, approvals; never in production builds |
| Form | Telegram, email (Resend), Google Sheets; Turnstile anti-spam |
| Analytics | Cloudflare Web Analytics and/or GA4 behind an own Consent Mode v2 banner |
| Releases | Preview on every push to `main`; production on a `v*` tag |

## Status

Anna considers the kit's engineering foundation weak and wants it reviewed with the new workflow before it grows further. See [`../../investigations/2026-11-web-kit-engineering-review.md`](../../investigations/2026-11-web-kit-engineering-review.md). Until that review concludes, client projects keep using the kit as it is.

## Other platforms

- **Shopify:** stores get a custom-designed theme. The kit's `shopify` preset is a skeleton.
- **WordPress:** rare, on request, outside the kit. No studio defaults yet.

## Checklists

- [`launch-checklist.md`](launch-checklist.md): before and after a site goes live.

## Open questions

- Admin/CMS approach for the `business` preset (kit ADR-0009 lists the options): Not yet decided.
