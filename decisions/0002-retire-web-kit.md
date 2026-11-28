# 0002: Retire the web kit; new client sites on Astro + Cloudflare; review panel as its own tool

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: accepted

Date: 2026-11-28

Supersedes the web-client part of [ADR 0001](0001-studio-sdd-setup.md) ("Web client copies keep the kit's own spec mechanism… OpenSpec is not added there"). The rest of 0001 stands.

## Context

- Client sites were generated from [`template-site-builder`](../projects/template-site-builder.md), a pnpm monorepo with three presets, a feature-module system, a built-in `/review` module and 18 ADRs. Only the `landing` preset works end to end.
- Anna considers the kit's engineering foundation weak ([investigation](../investigations/2026-11-web-kit-engineering-review.md)). Much of its complexity worked around cloud-session limits (no Cloudflare access, REST-only `gh`) that local sessions do not have.
- With the studio knowledge base and plugins, the "how" of building a site now lives in skills that update everywhere, so a template copied into every client repo is no longer the best place for it.
- The kit's review panel (moodboard, pin comments, approval) is valued, but it is tied to the kit's block library (the wireframe builder) and stores data in Cloudflare D1 and KV.

## Options considered

1. **Keep the kit and rework it** (the investigation's question): keeps the generated-site model, but most effort goes into the template, not client work.
2. **Retire the kit; build each site with Claude and the studio workflow**, with studio defaults in the KB and reusable pieces extracted when needed. Simple per project; loses the one-click generated site.
3. **Retire the kit, but keep the review module inside every site**: impossible without the block library and kit build.

Hosting, re-checked on 2026-11-28:

- **Cloudflare Workers with static assets:** static requests free and unlimited; dynamic Worker requests 100k/day on the free plan; unlimited deploys. Harder setup, but Claude can run `wrangler` in a local session. Needed anyway for the review tool's D1 and KV.
- **Netlify:** simplest setup, built-in forms (unlimited since April 2026), a Claude connector. Free plan is 300 credits per account per month; bandwidth 20 credits per GB (raised from 10 in April 2026); production deploys reported at 15 credits each. Tight during active development.

## Decision

Option 2.

- **`template-site-builder` is retired** and archived on GitHub (read-only, kept as a reference to borrow code from).
- **New client sites:** a fresh repo per client, built with Claude through the studio workflow (`explore` → `spec` → `build` → `finish`). Visible work in client repos follows OpenSpec changes, like iOS apps.
- **Default stack:** Astro (static HTML, good for SEO). A project may deviate with a reason in its own repo.
- **Default hosting:** Cloudflare. Netlify is an allowed exception (existing sites such as `sukhovilova-site`, or a client's request).
- **Review panel:** extracted from the kit into its own studio tool (moodboard, pin comments, approval; the wireframe builder is not carried over). Until it exists, a client approves on a preview link and Claude records the approval (what, when, by whom, link) in the project repo.
- **Studio defaults kept from the kit** (what every site gets, unless the brief says otherwise): a contact form (Telegram, email or Google Sheets, with Turnstile), privacy-friendly analytics behind a consent banner, legal pages, SEO basics plus AI-search visibility (`llms.txt`, JSON-LD), security headers (CSP), Lighthouse ≥ 90. They are listed in [`../platforms/web/README.md`](../platforms/web/README.md).

## Consequences

- Good: no template to maintain; each client repo is small and readable; studio rules and agents come from the plugins; one way of working for web and iOS.
- Bad: each site starts with more setup (no generated copy). The form handler and other reusable pieces must be extracted from the archive once, or rewritten.
- Follow-ups:
  - Build the standalone review tool (own repo and project card): specified and repo created 2026-11-28, see [`asta-review`](../projects/asta-review.md).
  - Extract the kit's form module into a reusable piece when the first new site needs a form.
  - `asta-studio-web` plugin: rewrite skills that assumed the kit; remove `promote-to-kit`.
  - ~~Archive the `template-site-builder` repository~~ done 2026-11-28.

## Update 2026-11-28

While specifying the review tool, Anna decided the hub **does** include a wireframe builder, but on one universal set of grey wireframe blocks that lives only in the hub (see the [glossary](../constitution/glossary.md#wireframe)). It does not depend on any site's block library, so the reason for not carrying the builder over no longer applies. Details: [`asta-review`](../projects/asta-review.md).
