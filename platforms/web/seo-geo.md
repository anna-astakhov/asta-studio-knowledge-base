# SEO and GEO

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

The studio standard for being found in search engines (**SEO**) and cited by AI assistants and AI search (**GEO**, generative engine optimisation: ChatGPT search, Perplexity, Google AI Overviews and Gemini, Copilot, Claude). It applies to every public client site unless the brief says otherwise.

GEO is not a separate trick: AI engines read the same pages search engines do, so good SEO is its base. On top of it, AI engines quote **passages**, not pages, and prefer clear, specific, consistent facts.

Who applies it: `asta-studio-web:client-kickoff` scaffolds the technical part, the build writes content by section 2, `asta-studio-web:launch-check` verifies it with [`launch-checklist.md`](launch-checklist.md). Project-specific choices (target questions, JSON-LD types used, check log) live in the client repo in `docs/seo.md`.

## 1. Technical

### Indexing and URLs

- One production host on `https://`; the other variant redirects with 301 (see the launch checklist).
- Every page has `<link rel="canonical">` with its absolute production URL.
- `robots.txt` allows indexing and has a `Sitemap:` line. `sitemap.xml` lists only canonical, indexable pages (Astro: `@astrojs/sitemap`).
- Preview and staging deployments are not indexable: `X-Robots-Tag: noindex` on every non-production host.
- A custom 404 page that returns status 404, not 200.
- Clean URLs: lowercase, words joined with hyphens, stable after launch. A changed URL gets a 301 from the old one.
- Several languages: one URL per language (for example `/en/`, `/uk/`), `<html lang>` set, `hreflang` links between versions including `x-default`. Never redirect automatically by browser language.

### Page metadata

- `<title>`: unique per page, about 50–60 characters, the main topic first, the brand last.
- `<meta name="description">`: unique per page, about 150–160 characters, says what the visitor gets.
- Social preview: `og:title`, `og:description`, `og:image` (1200 × 630), `og:url`, `og:type`, `twitter:card` = `summary_large_image`.
- Favicon set (see the launch checklist).

### Page structure

- Exactly one `<h1>` per page; headings go in order (`h2` under `h1`, no skipped levels).
- Semantic landmarks (`header`, `nav`, `main`, `footer`), real text instead of text inside images.
- Images: meaningful `alt`, `width` and `height`, modern formats, lazy loading below the fold.
- Link text says where it leads ("Prices for wedding photography", not "click here").
- Content is in the static HTML. Astro does this by default; AI crawlers mostly do not run JavaScript, so content loaded by scripts is invisible to them.

### Structured data (JSON-LD)

Every site:

- `Organization`, or a `LocalBusiness` subtype when the business has an address or a service area (with `address`, `telephone`, `openingHoursSpecification`, `areaServed`).
- `WebSite` with `name` and `url`.
- `sameAs` with the business's real profiles (social networks, Google Business Profile).

Per page, when it fits: `Service`, `Product` with `Offer` (only confirmed prices), `FAQPage` for a visible FAQ block, `BreadcrumbList` on multi-level sites, `Person` for the founder or expert, `Article` for blog posts.

Rules:

- JSON-LD repeats what the page shows; nothing invisible, no invented ratings or reviews. Unconfirmed values stay `toConfirm` and are left out of JSON-LD until confirmed.
- Google shows FAQ rich results only for a narrow set of sites, so `FAQPage` is kept for clarity to AI engines, not for a rich result.
- Validate with Google's Rich Results Test and validator.schema.org.

### Performance

- Lighthouse thresholds: see [`README.md`](README.md#what-every-site-gets).
- Core Web Vitals (field data in Search Console once the site has traffic): LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1.

### AI crawlers

AI companies use separate bots for search answers and for model training. Search and user bots must be allowed, or the site cannot be cited. Training bots are allowed too, by default ([ADR 0006](../../decisions/0006-allow-ai-training-bots.md)): `robots.txt` blocks no AI bot unless the client asks, with the reason in the client repo.

| Company | Search and user bots | Training bot |
|---------|------------------------------|-----------------------------------|
| OpenAI | `OAI-SearchBot`, `ChatGPT-User` | `GPTBot` |
| Anthropic | `Claude-SearchBot`, `Claude-User` | `ClaudeBot` |
| Perplexity | `PerplexityBot`, `Perplexity-User` | — |
| Google | `Googlebot` (also feeds AI Overviews) | `Google-Extended` (a robots.txt token, not a separate bot) |
| Microsoft | `Bingbot` (also feeds Copilot) | — |
| Apple | `Applebot` | `Applebot-Extended` |

- Cloudflare can block AI crawlers and rewrite `robots.txt` at the zone level, and does so by default on some new zones. Check the zone's bot and AI crawler settings so they match the site's `robots.txt`.
- `/llms.txt`: a Markdown file at the site root ([llmstxt.org](https://llmstxt.org)): an `#` heading with the business name, a `>` one-paragraph summary, then `##` sections listing the key pages as links with one line each. It is cheap to add; no major engine has confirmed that it uses it, so it never replaces the rest of this page.

## 2. Content

Applies to every page Claude drafts and every text the client sends.

- **Target questions first.** Before writing, list 5–10 real questions the audience asks (from the client, from "People also ask", from asking AI assistants what people ask about the topic, later from Search Console). Record them in the client repo `docs/seo.md`. One main topic per page.
- **Answer first.** Each section opens with a direct answer in one or two sentences, then the details. Each passage makes sense on its own, because AI engines quote passages.
- **Headings in the visitor's words.** Phrase `h2`s the way people ask or search ("How long does a wedding shoot take"), not as slogans.
- **Specific facts.** Numbers, places, dates, names, prices, durations, guarantees. Vague claims ("best quality") are neither ranked nor quoted. Every unverifiable fact is `toConfirm` until the client confirms it.
- **Structure that extracts well.** Lists for steps, tables for comparisons and prices, a visible FAQ block with real questions.
- **The same identity everywhere.** Business name, address and phone written the same way on the site, in JSON-LD, in Google Business Profile and in social profiles.
- **Trust.** Who is behind the business, their experience and credentials, real photos, real reviews used with permission, contact details and imprint.
- **Fresh where it ages.** Prices, schedules and offers show a "last updated" date.
- **Each language written for its readers.** A translation is reviewed by a fluent speaker before launch.
- **Off-site presence.** For local businesses, a Google Business Profile owned by the client. Mentions on relevant directories and third-party sites help AI answers; they are the client's to build, Claude can list where.

## 3. Analytics

The aim: know whether people and AI engines find the site, and whether visits turn into leads. Account owners: [`../shared/accounts-and-ownership.md`](../shared/accounts-and-ownership.md).

| Tool | What it answers | Consent needed |
|------|-----------------|----------------|
| Google Search Console (domain property, verified by DNS) | Which Google queries show the site, clicks, indexing errors, Core Web Vitals | No: no code on the site |
| Bing Webmaster Tools (can import from Search Console) | The same for Bing, whose index also feeds Copilot and other AI search | No |
| GA4 behind the consent banner (studio default, see [`README.md`](README.md#what-every-site-gets)) | Visits, sources, leads | Yes |
| [Plerdy](https://www.plerdy.com/) behind the consent banner, **only if the client wants it** (see below) | How visitors behave on a page: heatmaps, session recordings, JS and 404 errors | Yes |
| Cloudflare bot and AI crawler analytics (where the plan offers it) | Which AI crawlers fetch the site and how often | No: server side |
| Manual GEO check | Whether AI assistants mention or cite the business | No |

Set up at launch:

1. Search Console and Bing Webmaster Tools verified; sitemap submitted to both.
2. GA4: form submission recorded as a key event (`generate_lead`).
3. GA4: a custom channel group "AI assistants" before the default channels, matching the referrer or source `chatgpt.com|openai.com|perplexity.ai|claude.ai|gemini.google.com|copilot.microsoft.com` (ChatGPT also adds `utm_source=chatgpt.com` to its links).
4. Baseline in the client repo `docs/seo.md`: launch date, the target questions, the first GEO check.

Manual GEO check: ask the target questions in ChatGPT (search on), Perplexity, Google (AI Overview) and Claude; record per question whether the business is mentioned or linked and which competitors are. Log it in `docs/seo.md` with the date.

### Plerdy (optional, at the client's request)

Added when the client wants to see how visitors behave on the site, not by default: every script adds weight and a line in the privacy policy.

- **Free plan only.** No paid plans, no add-ons and no Plerdy MCP (the MCP is paid only). Free limits as of 2026-12-01: one site, 100 page views a day, heatmaps on 3 pages, 500 session recordings in total, data kept 1 month.
- **Heatmap pages:** the home page, the page with the main form and the most visited page.
- **After consent only:** the script loads through the same consent banner as GA4; rejecting loads no Plerdy.
- **The client owns the account**, as with GA4 and Search Console; Anna is added as a user.
- **Privacy policy** names Plerdy (operator in Ukraine, data hosted in Germany, per Plerdy's own policy).
- **CSP:** Plerdy's script and data domains are added to `public/_headers`.
- **Performance:** Plerdy does not publish the script weight. PageSpeed Insights runs without consent, so it never loads Plerdy: on the first site, run Lighthouse in Chrome DevTools after accepting consent and record the result here.

Read the numbers as a lower bound: visitors who reject consent are not in GA4, and many AI visits arrive without a referrer and show as direct traffic.

## Open questions

- Plerdy's exact script and data domains for the CSP, and its effect on Lighthouse: Not yet documented (fill in on the first site that uses it).
- How often the GEO check and the Search Console review run after handoff, and who runs them: Not yet decided.
