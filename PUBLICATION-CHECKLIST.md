# Publication red-team checklist

## Content and evidence
- [ ] Confirm the current product URL and deployed status before release.
- [ ] Keep 104 tests described as the combined result of three separate local suite runs.
- [ ] Do not claim production p95/p99, throughput, cost savings, customer outcomes or reduction in vacancy duration without fresh measurements.
- [ ] Keep the distinction between client replay simulation and server concurrent-duplicate integration testing.
- [ ] Keep the limitations on production response-loss and comprehensive multi-tab testing.
- [ ] Reconfirm the last-known owner/listing count or omit it.
- [ ] Competitor descriptions remain attributed to vendor-published sources reviewed 20 December 2026; verify links and date again before release.

## Privacy and product screenshots
- [x] Screenshots originate from genuine user-provided product captures.
- [x] PG name and locality text are blurred in the public screenshot copies.
- [x] Exact third-party PG detail URL is not included in the public page.
- [ ] Confirm owner permission before publishing any unredacted property name, locality, rent, phone number or listing URL.
- [ ] Review screenshots for any other personal or account information before release.

## Static site quality
- [ ] Open the page locally in Chrome/Edge and inspect desktop width (1440px), tablet (768px) and mobile (390px).
- [ ] Check all five diagrams and two screenshots load.
- [ ] Test mobile navigation with keyboard and touch.
- [ ] Check reduced-motion behaviour and keyboard focus visibility.
- [ ] Verify external links and live product availability.
- [ ] Confirm the page has one H1, meaningful image alt text and a skip link.
- [ ] Confirm Open Graph preview after deployment.

## GitHub Pages release
- [ ] Create `20nanduc/ziflet-case-study` as a separate public repository.
- [ ] Do not change the visibility of `20nanduc/ziflet`.
- [ ] Copy only this static site package; do not include application source, secrets, local backups or unredacted screenshots.
- [ ] Enable GitHub Pages from the `main` branch root.
- [ ] Verify `https://20nanduc.github.io/ziflet-case-study/` after publication.
- [ ] Recheck the rendered production URL and social preview.
- [ ] Obtain explicit user approval before repository creation, public push or deployment.
