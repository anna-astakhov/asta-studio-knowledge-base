# Web

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: draft

Client websites. Each site is its own repo, built with Claude through the studio workflow ([ADR 0002](../../decisions/0002-retire-web-kit.md)). The former web kit [`template-site-builder`](../../projects/template-site-builder.md) is retired and kept only as a reference to borrow code from.

## Defaults

A project may deviate; write the reason in the project repo.

| Area | Default | Notes |
|------|---------|-------|
| Framework | Astro, TypeScript strict | Static HTML output, good for SEO |
| Hosting | Cloudflare (Workers with static assets) | Netlify allowed as an exception (e.g. `sukhovilova-site`, or a client's request) |
| Previews | A preview URL per branch or pull request | The client approves on a preview link |
| Specs | OpenSpec changes in the client repo (`asta-studio` schema) | Same as iOS apps |
| Fonts | See [`../../design/taste.md`](../../design/taste.md#typography) | Inter Tight unless chosen otherwise |

## What every site gets

Unless the brief says otherwise:

- **Contact form** to Telegram, email or Google Sheets (any combination), with Cloudflare Turnstile against spam. The kit's form module is the reference implementation; extract it once into a reusable piece when the first new site needs a form.
- **Analytics** behind an own consent banner (Consent Mode v2): rejecting loads no analytics.
- **Legal pages:** privacy policy and imprint with the real operator.
- **SEO basics:** titles, descriptions, social preview image, `robots.txt`, sitemap, favicon.
- **AI-search visibility:** JSON-LD and `/llms.txt`.
- **Security headers:** CSP and the usual headers in `public/_headers` (works on Cloudflare and Netlify).
- **Quality bar:** Lighthouse (mobile) performance ≥ 90, accessibility ≥ 95, best practices ≥ 90; the rules in [`../../design/rules.md`](../../design/rules.md).
- **Unverifiable facts** (prices, numbers, testimonials) are marked `toConfirm`, never invented.

## Client review

Moodboard and wireframe are reviewed in the hub [`asta-review`](../../projects/asta-review.md): the client opens a secret link, pins comments and approves; each approval is a frozen snapshot with a fingerprint and a date, kept in the hub's history. Claude drafts the wireframe as `wireframe.json` (schema at `https://asta-review.zhmenka.workers.dev/wireframe.schema.json`) and Anna imports it. After the wireframe is approved, Anna downloads `wireframe.json` and `approval.md` and Claude commits both to the client repo, so the repo holds a copy of the contract. The design stage and the built site are still approved on the preview link and recorded in the client repo. See [`../../studio/client-lifecycle.md`](../../studio/client-lifecycle.md).

## Never suggest

Framer, Vercel, or a fixed section order for landings.

## Other platforms

- **Shopify:** stores get a custom-designed theme. No studio defaults yet.
- **WordPress:** rare, on request. No studio defaults yet.

## Checklists

- [`launch-checklist.md`](launch-checklist.md): before and after a site goes live.

## Open questions

- Admin/CMS approach for business sites (the kit's ADR-0009 lists the options): Not yet decided.
- Where the reusable form handler lives (a small repo, or copied per project): decide with the first new site that needs a form.
