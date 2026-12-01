# Web launch checklist

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

Studio-level checks for any public website, whatever it is built with. Project-specific steps (exact menu paths for its hosting) live in the project repo.

On the live domain, on desktop and on a phone:

## Address and access

- [ ] Opens on `https://` at the production host; the other variant (`www` or root) redirects there with 301.
- [ ] Review or staging routes return 404 in production.

## Navigation and content

- [ ] Every menu item and anchor reaches its section; the mobile menu opens and closes.
- [ ] Every call to action leads somewhere that works.
- [ ] No placeholder or `toConfirm` content left.

## Forms

- [ ] One test submission per channel; each arrived; email not in spam; anti-spam shows no error.

## Privacy and legal

- [ ] Consent banner on first visit; rejecting loads no analytics; accepting records a visit.
- [ ] Privacy policy and imprint show the real operator.
- [ ] If the site uses Plerdy ([`seo-geo.md`](seo-geo.md#plerdy-optional-at-the-clients-request)): it loads only after consent, the privacy policy names it, and its domains are in the CSP with no console errors.

## Search and sharing

Standard: [`seo-geo.md`](seo-geo.md).

- [ ] `robots.txt` allows indexing and points to the sitemap; no `noindex` in the page source.
- [ ] AI bots (search and training) are not blocked, neither in `robots.txt` nor in the Cloudflare bot and AI crawler settings, unless the client asked otherwise.
- [ ] Every page: canonical URL on the production host, unique title and description, exactly one `h1`.
- [ ] JSON-LD parses, passes the Rich Results Test and matches the visible content.
- [ ] `/llms.txt` opens and lists the key pages.
- [ ] A non-existent URL returns the 404 page with status 404.
- [ ] Preview hosts send `X-Robots-Tag: noindex`.
- [ ] Social preview (title, description, image) correct in a messenger; favicon shows.

## Quality

- [ ] PageSpeed Insights (mobile): performance ≥ 90, accessibility ≥ 95, best practices ≥ 90.
- [ ] Keyboard: every interactive element reachable with visible focus.

## After launch

- [ ] Google Search Console and Bing Webmaster Tools verified, sitemap submitted to both; client added as owner.
- [ ] GA4: form submission is a key event; "AI assistants" channel group set up.
- [ ] Client repo `docs/seo.md`: target questions, launch date and the first GEO check recorded.
- [ ] Release tag, date and where the approvals are recorded noted on the project card.
