# Web launch checklist

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

Studio-level checks for any public website, whatever it is built with. The web kit's runbook (`docs/new-project.md`, section 9) has the kit-specific version with exact menu paths; use both.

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

## Search and sharing

- [ ] `robots.txt` allows indexing and points to the sitemap; no `noindex` in the page source.
- [ ] Social preview (title, description, image) correct in a messenger; favicon shows.

## Quality

- [ ] PageSpeed Insights (mobile): performance ≥ 90, accessibility ≥ 95, best practices ≥ 90.
- [ ] Keyboard: every interactive element reachable with visible focus.

## After launch

- [ ] Optional: Google Search Console property verified and sitemap submitted.
- [ ] Release tag, date and approved setup revision recorded on the project card.
