# Web

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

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
- **Optional, at the client's request:** Plerdy heatmaps and session recordings on the free plan, behind the same consent banner ([`seo-geo.md`](seo-geo.md#plerdy-optional-at-the-clients-request)).
- **Legal pages:** privacy policy and imprint with the real operator.
- **SEO and GEO** (search engines and AI search) by [`seo-geo.md`](seo-geo.md): canonical URLs, titles and descriptions, social preview image, `robots.txt` and sitemap, JSON-LD, `/llms.txt`, all AI bots allowed, content written answer-first, Search Console, Bing Webmaster Tools and AI-referral tracking.
- **Security headers:** CSP and the usual headers in `public/_headers` (works on Cloudflare and Netlify).
- **Quality bar:** Lighthouse (mobile) performance ≥ 90, accessibility ≥ 95, best practices ≥ 90; the rules in [`../../design/rules.md`](../../design/rules.md).
- **Unverifiable facts** (prices, numbers, testimonials) are marked `toConfirm`, never invented.

## Client review

About, moodboard and wireframe are made and approved in the review hub [`asta-review`](../../projects/asta-review.md) (https://review.annaastakhova.com): the client opens a secret link (no account), pins comments and approves; each approval is a frozen snapshot with a fingerprint and a date, kept in the hub's history. Claude drafts the wireframe as `wireframe.json` (schema at https://review.annaastakhova.com/wireframe.schema.json) and Anna imports it. After approval, Anna downloads the exports (`about.md`, `wireframe.json` + `approval.md`) and Claude commits them to the client repo, so the repo holds a copy of the contract. Design and build are approved on the site's preview link, and Claude records the approval (what, when, by whom, link) in `docs/approvals.md`. See [`../../studio/client-lifecycle.md`](../../studio/client-lifecycle.md).

## Never suggest

Framer, Vercel, or a fixed section order for landings.

## Other platforms

- **Shopify:** stores get a custom-designed theme. No studio defaults yet.
- **WordPress:** rare, on request. No studio defaults yet.

## Checklists

- [`seo-geo.md`](seo-geo.md): SEO and GEO standard (technical, content, analytics).
- [`launch-checklist.md`](launch-checklist.md): before and after a site goes live.

## Open questions

- Admin/CMS approach for business sites (the kit's ADR-0009 lists the options): Not yet decided.
- Where the reusable form handler lives (a small repo, or copied per project): decide with the first new site that needs a form.
