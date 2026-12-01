# Accounts and ownership

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: draft

Who owns which account, and how secrets are handled. The rule: **the client owns the client's things from the start**; moving ownership later is slower and riskier.

## Client web projects

| Account | Owner | Anna's access | Notes |
|---------|-------|---------------|-------|
| Domain registrar | Client | None, or temporary | Client changes nameservers when asked |
| DNS zone (Cloudflare by default) | Anna's Cloudflare account, unless transferred | Owner | Agree before release who keeps hosting |
| Production hosting (Cloudflare by default, Netlify as an exception) | As above | Owner | |
| GitHub repository | Anna, until transferred | Owner | Transfer via Settings → General → Danger Zone → Transfer ownership |
| GA4 property | Client | Administrator | Add the client as Administrator |
| Google Search Console (domain property) | Client | Owner while building, verified by DNS | Add the client as Owner; see [`../web/seo-geo.md`](../web/seo-geo.md#3-analytics) |
| Bing Webmaster Tools | Client | Administrator | Can import the site from Search Console |
| Google Business Profile | Client | Manager | Only for businesses with an address or service area |
| Lead inbox / Google Sheet | Client | Shared | |
| Shopify store | Client | Collaborator or staff account | Not yet documented in detail |

## Own iOS apps

| Account | Owner | Notes |
|---------|-------|-------|
| Apple Developer Program | Anna | Not enrolled yet; see [`../ios/README.md`](../ios/README.md#accounts) |
| App Store Connect apps | Anna | |
| GitHub repositories | Anna | Public for portfolio, or a public mirror |

## Studio repositories

`asta-studio-knowledge-base` and `asta-studio-ai-plugins` are private repos in Anna's GitHub account.

## Secrets

- Anna adds secrets herself (GitHub Actions secrets, `.dev.vars`, Xcode configuration). Never paste them into chat.
- Never commit secrets or `.env` files. Example files (`.dev.vars.example`) hold names only.
- Editing a token's permissions is preferred over rolling it when other things depend on its value (the former kit's review links did).

## Open questions

- Who keeps hosting after launch is agreed per client and recorded on the project card (no default).
