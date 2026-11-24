# Session handoff

Updated 19 November 2026.

## Repository state

- The project is an Astro site deployed on Cloudflare Pages. Follow `AGENTS.md`: build from the repository root and publish `dist/`.
- `docs/ROADMAP.md` has a local change adding an unchecked task to protect the enquiry forms with invisible Cloudflare Turnstile. The task calls for server-side Siteverify checks in `functions/api/contact.js`, a Pages Function secret, separate development and production keys, retry behavior that preserves entered details, and checks of both forms and direct API submissions.
- `git status` also shows several untracked SEO CSV exports in `docs/seo-data/`. Preserve them. They are research inputs and have not been staged or committed in this session.
- No code, tests, build, or deployment were run for the roadmap edit.

## Recent SEO investigation

The query `storage west auckland` appears in saved reports, but the exact recent impression drop could not be confirmed. The October 13 Search Console archive reports 318 impressions, 0 clicks, and average position 11.59. The October 22 visibility snapshot reports 363 impressions, 0 clicks, and average position 13.92, with two pages attributed to the query. The reporting windows differ or are not recorded, so these values are not a valid period-over-period comparison.

The connected GSC Wizard service reported that its trial had ended, so live Search Console data was unavailable. To investigate the drop, restore access and compare a recent complete 28-day period with the preceding 28 days, using query and page dimensions. Confirm which canonical pages receive impressions before changing content or URLs.

## Next steps

1. Review the existing local changes and SEO exports before staging anything.
2. Refresh `docs/ROADMAP.md`'s form and current-state sections, which still contain outdated `mailto:` wording, then implement Turnstile when ready.
3. For implementation, inspect `src/components/QuoteForm.astro`, `functions/api/contact.js`, and `docs/contact-form.md`. Keep the form's retry and delivery-failure behavior intact.
4. Run `npm run build` and `npm run check:site` after application changes, as required by `AGENTS.md`.
5. Do not treat the October SEO snapshots as current trend data. Record date ranges on any new exports.

## Project references

- SEO priorities and evidence: `docs/ROADMAP.md`, section 13.
- Enquiry delivery configuration: `docs/contact-form.md`.
- Brand and copy constraints: `docs/brandvoice-visual-identity.md`.
- Archived crawl and performance exports: `docs/seo-data/`.
