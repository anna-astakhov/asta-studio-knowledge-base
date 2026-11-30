# 0006: Client sites allow AI training bots by default

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: accepted

Date: 2026-11-30

## Context

AI companies crawl the web with two kinds of bots: search and user bots, which fetch pages to answer and cite them (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot` and others), and training bots, whose pages go into model training (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`). Search bots must be allowed for GEO. Training bots were an open question in [`../platforms/web/seo-geo.md`](../platforms/web/seo-geo.md). Cloudflare, the default hosting, can block AI crawlers at the zone level.

## Options considered

1. Allow by default: the business's facts can become part of what models know without a live search; nothing to configure per site. Con: the client's texts are used for training without payment.
2. Block by default: protects the content. Con: less presence in model knowledge; an extra setting to keep in sync with Cloudflare.
3. Ask each client: fits each client, but every kickoff gets a question most clients cannot judge.

## Decision

Option 1. Client sites are marketing sites whose goal is to be known and recommended, so the studio allows all AI bots, search and training, unless the client asks otherwise; the reason for an exception goes into the client repo.

## Consequences

- `robots.txt` blocks no AI bot; the Cloudflare zone's bot and AI crawler settings must not block them either (checked at launch).
- `seo-geo.md`, the launch checklist and `asta-studio-web:launch-check` follow this default.
