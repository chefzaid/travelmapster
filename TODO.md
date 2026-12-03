# Roadmap

Planned work only; shipped behavior is listed in [features](docs/features.md). Keep the
[product principles](docs/features.md#product-principles) when adding features, and record
material design changes as an [ADR](docs/architecture.md#adr-process).

- [ ] Google and Facebook login, linked to existing accounts ([ADR 0003](docs/adr/0003-sessions-and-csrf.md)) *(waiting: see Needs Input › Social login providers)*
- [ ] Travel albums: give each pinned place a description and a photo album instead of a single photo link *(waiting: see Needs Input › Photo storage)*

## Bugs to fix

Bugs, failing checks, security findings and code smells found while working on another task. Each entry names the file or area, what is wrong, and how to reproduce it.

- [ ] Container image findings. The 2026-10-04 platform Trivy scan found 4 critical Debian bookworm findings in image `1.8.1` (Perl, zlib minizip). The runtime base is still `node:22.22.2-bookworm-slim` (`Dockerfile`, `NODE_IMAGE`), so `1.10.0` probably still carries them: rescan, and clear them with a base that drops those packages (for example an Alpine or distroless Node image) or record why they are not exploitable here. The database setup Job (`infra/k8s/database-setup-job.yaml`) renders the same PostgreSQL image as the other applications: `postgres:18.6-bookworm@sha256:b939b3851e2c…` is an amd64-only build from 2026-08-13; the tag now points to `sha256:bbf83594798e…` (rebuilt 2026-10-21) and the platform runs `sha256:3725f4e2499e…` (2026-09-19). The 2026-10-04 platform Trivy scan found critical Debian bookworm findings in this image (Perl, zlib minizip) with no Debian fix; the platform accepted them for its own PostgreSQL until 2026-11-04 ([swirl-cloud security](https://github.com/chefzaid/swirl-cloud/blob/main/docs/security.md#vulnerability-triage)), not for this repository. Recheck on the platform's Grafana **Trivy Security Reports** dashboard or with `trivy image --severity CRITICAL <image>`, then move to the current digest or a variant without the affected packages, or record an exception here. *(found by: Infra Agent, swirl-cloud TODO §21)* *(waiting: see Needs Input › Container image base)* *Rescan 2026-12-03 (platform Trivy Operator, running image `1.13.3`):* one critical finding is left, CVE-2023-45853 in `zlib1g` 1:1.2.13.dfsg-1 (no Debian fix; the minizip code is not built into `zlib1g`, which the platform records as not present for its own Debian images); the Perl ones are gone.
- [x] Untranslated confirmation when recording a trip as visits: `completeTrip` in `public/js/trip-visits.js` builds its message from English template literals ("{place}: a visit from {date} to {date}", "and wishes move from your wishlist to the places you have been", "You can edit visits on the place's card."), so it stays English in every language. Reproduce: choose Français in Settings, open a past trip and press ✅ Record as a visit. Fix: translate each part with `t()`/`tn()` and join the visits with `joinList()`. *(found by: Coding Agent)* Fixed: each part is translated and the visits are listed with `formatList()`; the "Trip: …" note saved on each visit is translated too.
- [x] Two-step sign-in test failing at a 30-second boundary: `test/integration/security.test.js` replays the code that turned two-step on by computing it again from the clock, so when the TOTP step turns between the two calls the "replayed" code is a new, valid one and sign-in succeeds (200, not 400); the next test then fails on the secret left behind. Seen in CI on 2026-10-31. Reproduce: run the test across a step boundary. Fixed: the test keeps the enabling code and replays that. *(found by: Coding Agent)*
- [x] Landing page layout shift over budget on CI: `test/e2e/performance.spec.js` measured a Cumulative Layout Shift of 0.134 (budget 0.1) on both attempts in CI run 120 (commit fd73631, 2026-10-31); locally, at 4× and 8× CPU slowdown and with fonts held back 4 s, it stays at 0.006, from the demo's Lived and Transit items appearing in the legend. Not reproduced yet. The test now logs each shift with what moved, so the next failure names the element. *(found by: Coding Agent)* Done: CI run 23 (2026-11-15) named the hero's buttons and note. On the Ubuntu runner the fallback for Nunito is DejaVu Sans, much wider, so the fonts swapping in at about 1.3 s reflowed the hero (reproduced locally at 0.189 with fontconfig mapping system-ui to DejaVu Sans and the fonts held back 1.5 s). The fonts now use `font-display: optional` and Nunito is preloaded like Fredoka: 0 to 0.008 with late fonts, and the web fonts still show when they arrive in time.
- [ ] Flaky e2e: `test/e2e/flights.spec.js` › towns counted for states and provinces timed out once (2026-11-14, full local run with 2 workers) in `markCity` (`test/e2e/helpers.js`): after jumping from Houston to Sydney, the card's "Been there" button stayed "outside of the viewport" for 60 s. Not reproduced since: alone 4 of 4 passed, and a script flying Austin → Houston → Sydney at 1× and 6× CPU slowdown saw the card settle in place within half a second each time. If it happens again, record the map's center and the popup's position at the failure to tell a slow fly-to from a card left on another copy of the world. *(found by: Coding Agent)*
- [x] Untranslated map filter label: `describeDetailFilter` in `public/js/details.js` wrote "not rated" in English in the legend's filter chip in every language. Reproduce: choose Français, filter Places by "Not rated"; the legend says "not rated". Fixed with `t()`, alongside the new "with {name}" part. *(found by: Coding Agent)*
- [x] English-only list commas and print title: `public/js/embed.js` (embedded map stats), `passport-share.js` (longest trip), `passport.js` (countries by year), `places.js` (import summary) joined parts with `, `, and `printing.js` built the timeline's print title from English words. Reproduce: choose العربية and import a file, or choose Français and print the map with the timeline open. Fixed with `joinList()` and translated titles. *(found by: Coding Agent)*
- [x] Untranslated budget summary: `budgetSection` in `public/js/trip-extras.js` wrote "€780.00 of €1,000.00" with an English "of" in every language. Reproduce: choose Deutsch and plan a budget. Fixed with `t('{spent} of {planned}')`. *(found by: Coding Agent)*
- [x] Moving a guest map into an account dropped its "days that do not count" periods and travel documents: `moveGuestMap` in `public/js/guest.js` copied only the ledger's rules and planned stays. Reproduce: as a guest, add a residence permit period in the Ledger tab, then sign up; the period is gone. Fixed: periods, documents and flights move too. *(found by: Coding Agent)*
- [x] Untranslated audit log entries: `public/js/orgs.js` showed each entry's action ("viewed business-day counts") as stored, in English, in every language. Reproduce: choose Español and open the organization audit log. Fixed with a table of the recorded actions, translated. *(found by: Coding Agent)*
- [x] Code smell: a place's name without its country (`name.split(',')[0]`) was written out in twelve places across eleven modules (`cards.js`, `places.js`, `ledger.js`, `memories.js`…), some trimming it and some not. Fixed with one `shortPlaceName()` in `public/js/geo.js`. *(found by: Coding Agent)*
- [x] Untranslated wishlist months in Places: `placeItem` in `public/js/places.js` wrote "Best {months}" in English for a wish with good months, in every language. Reproduce: choose Français and give a wish its best months. Fixed with the translated `t('Best {months}')` the cards already use. *(found by: Coding Agent)*
- [x] Landing page weight creeping back to the budget: 988 KB of 1,000 KB on 2026-10-31 after a day of new features, all imported statically from `app.js` and so loaded on the landing page. Reproduce: `npx playwright test test/e2e/performance.spec.js` and read the logged figures. Fixed: the Trips and Ledger tabs load when first opened, and the trip planner, the rule dialog and sign-in security load on first use through `lazy.js`; docs/development.md says how to keep it so. *(found by: Coding Agent)*
- [x] Landing page at the edge of its performance budget: `test/e2e/performance.spec.js` measures 988–990 KB of the 1,000 KB page weight and a Largest Contentful Paint of about 3.8 s of the 4 s budget on the mid-range phone profile (it was about 2.7 s when the budget was set), so it fails under the load of the full browser run (seen on 2026-10-31, passing alone). Reproduce: `npx playwright test test/e2e/performance.spec.js` and read the logged figures. Fix: find what grew since the budget was set (the translations' loading before the first paint, more modules on the first load) and win the margin back. *(found by: Coding Agent)* Fixed: the presentation was hidden until all of the app's ~100 modules had loaded, and translating the page rewrote its text even in English, painting it again; `start.js` now shows it first (a press on its buttons waits for the app), unchanged text is left alone, and sign-in security, the importers' readers and the archive writers load on first use: 968 KB and 1.3–1.5 s.
- [x] Lists joined with an English comma: 17 places in `public/js` (for example `transitNote` in `passport.js`, "Transit only, not counted: {names}.") join names with `', '`, so Arabic shows a Latin comma instead of `،` and no language gets its own "and". Reproduce: choose العربية in Settings, mark two layovers, open the passport. Fix: use `formatList()` from `i18n.js` (`Intl.ListFormat`), as the passport's streaks do. *(found by: Coding Agent)* Fixed: lists that read as a sentence use `formatList()` ("Mar and Sep", "Lisbon and Porto"), plain enumerations and field values use `joinList()` with each language's comma, and docs/development.md says so.
- [x] Untranslated "Capital" on a capital's card: `public/js/cards.js` wrote ` · ★ Capital` after the country name as a plain string, so it stayed English in every language. Reproduce: choose Français in Settings and click Paris; the card reads "France · ★ Capital". Fixed: the label is translated. *(found by: Coding Agent)*
- [x] The side panel covers half of the map on wide screens and cannot be put away: `#panel` (`public/js/panel.js`, `public/css/layout.css`) has a collapse handle only as a bottom sheet on phones, so on a laptop the countries under the panel cannot be seen or clicked, even zoomed out. Reproduce: open the app at 1280 px wide; the panel always covers the left of the map. Fix: a button that folds the panel to a narrow strip and opens it again, remembered in this browser, with the map's padding following it. *(found by: owner)* Fixed: a tab on the panel's edge folds it away and back ("Show panel" while folded), remembered in this browser; choosing a tab, the sign-in form or the skip link opens it again, cards and fly targets use the freed space, and phones keep the bottom sheet. The "Days" legend button no longer looks struck through while off.
- [x] Wrong continent for island countries: `scripts/build-map-data.js` maps Natural Earth's "Seven seas (open ocean)" to Oceania, so Mauritius, Seychelles and Saint Helena (Africa) and the Maldives (Asia) count toward Oceania in the passport's continents (and South Georgia, the British Indian Ocean Territory, the French Southern Lands and Heard Island, which have no inhabited continent). Reproduce: mark Mauritius "Been there"; the passport shows Oceania. Fixed: the build gives them the continent of their UN M49 region (Africa, Asia, South America; Heard Island stays in Oceania); travelers who have been to them see their continent counts move. *(found by: Coding Agent)*
- [x] No towns in the overseas territories split from France, Norway and the Netherlands (French Guiana, Guadeloupe, Martinique, Réunion, Mayotte, Svalbard, Caribbean Netherlands): GeoNames files them under their own country codes, which matched no shape before ADR 0024, so `public/data/cities*` has none. Reproduce: zoom into Réunion; no town names. Fix: run the full `node scripts/build-map-data.js <folder>` with GeoNames `cities500.txt` (see docs/development.md) and commit the data. *(found by: Coding Agent)* Fixed: the coding agent's environment now reaches download.geonames.org; the full rebuild (borders unchanged) gives Cayenne, Fort-de-France, Pointe-à-Pitre, Saint-Denis, Mamoudzou, Longyearbyen and Kralendijk their towns, and `test/map-data.test.js` checks each territory has some.
- [x] Console errors while the map loads: hovering or clicking the map before its style had loaded queried the `cities` layer before it existed ("The layer 'cities' does not exist in the map's style"), seen in browser tests under load. `public/js/map.js` now queries only the layers that exist. *(found by: Coding Agent)*
- [x] Intermittent browser test failures, from showing the landing page before the map loads: a sign-up made before the map was ready could be undone by the page's first, signed-out look at the session, and tests used the map before it existed. The page now lets a session started meanwhile win, marks `#app[data-map="ready"]`, and the journeys wait for it; three full runs in a row pass. *(found by: Coding Agent)*
- [x] Slow first paint on phones: the landing page's Largest Contentful Paint on a mid-range phone was about 6.5 s; the landing panel now shows while MapLibre and the map data load (about 2.7 s), and the budget is 4 s. *(found by: Coding Agent)*
- [x] Files over the 500-line limit: `public/js/app.js` (527 lines, grown by guest mode and friends), `public/js/days.js` (656), `test/days.test.js` (519) and `test/frontend.test.js` (521). Reproduce: `wc -l` on them. Fixed: tabs and place saving moved to `tabs.js` and `place-store.js`, the evidence and rule checks to `ledger-evidence.js` and `ledger-rules.js`, and their tests to `ledger-rules.test.js` and `io.test.js`. *(found by: Coding Agent)*
- [x] Untranslated labels passed to helper functions: `public/js/ledger-report.js` builds the evidence report's date fields with `input('from', 'From', 'date')` and `input('to', 'To', 'date')`, so "From" and "To" stay English in every language (`scripts/i18n.js strings` only flags literals of two words or more). Reproduce: choose Français in Settings, open the Ledger tab; the evidence report's dates are labelled "From" and "To". Fix: wrap them in `t()`, and look for other one-word labels handed to helpers the same way. Fixed: those and 20 more (the passport cards, the map's atlas lines, population figures, dialog button defaults and others) are translated, an unused label table is gone, and `scripts/i18n.js strings` now also flags one-word labels handed to functions. *(found by: Coding Agent)*

## Needs Input

Parts of tasks that cannot advance without the owner's decision or information. Only the part needing input is set aside here; the rest of the task keeps moving. Answer under the item, and the next agent run applies the answer and removes the entry.

- [ ] **Container image base.** Clearing the findings needs an image build and a Trivy scan, which the coding agent's environment cannot run (no Docker daemon, no Trivy), and a choice the platform shares. Which way? (a) Node runtime on Alpine (`node:22-alpine`): no Perl, current zlib; `bcrypt` ships no musl prebuild, so the `deps` stage needs `python3 make g++` to compile it, and the `LIBC=glibc` workaround goes. (b) Distroless (`gcr.io/distroless/nodejs22-debian12`): still Debian 12, no shell, so the `HEALTHCHECK` and `CMD` change; whether zlib1g is still present needs a scan. (c) Keep bookworm-slim and record an exception, if the findings are not reachable here (the app runs no Perl and Node bundles its own zlib). For the database setup Job: switch to `postgres:18-alpine` (it only runs `psql`), or keep the image the other applications use? Please paste the current `trivy image --severity CRITICAL` result for `1.10.0` if you have it. *(task: Bugs to fix › Container image findings; asked by: Coding Agent)*
  - Answer:
- [ ] **Social login providers.** Google and Facebook sign-in needs an OAuth client for each (client ID and secret, stored as platform secrets) and the production redirect URL. Do you want both, or Google first? Should an existing account be linked only after the traveler signs in with their password (safest), or also when the provider's verified email matches (needs the email task first)? *(task: Google and Facebook login; asked by: Coding Agent)*
  - Answer:
- [ ] **Transactional email provider.** Email verification, password reset, ledger email alerts and the "On this day" digest all need a sender. Which provider (for example Postmark, Amazon SES, Brevo, or the platform's own SMTP relay), which sending domain, and SMTP or the provider's HTTP API? An ADR records the choice as a new external dependency. *(task: Accounts and trust › Email address; Day ledger › Email alerts; Product features › "On this day" email digest; Technical foundation › Background jobs; asked by: Coding Agent)*
  - Answer:
- [ ] **Photo storage.** Albums, travel books and photo uploads need S3-compatible object storage. Which service (the platform's MinIO, Cloudflare R2, Scaleway, AWS S3…), which bucket and region, and what quota per plan (free and Pro)? The app would resize on the server and strip location metadata from anything shown publicly. *(task: Travel albums; Commercial foundation › Photo storage; Keepsakes › travel book; asked by: Coding Agent)*
  - Answer:
- [ ] **Paid plans and payments.** Plans, entitlements, plan pricing on the landing page, referrals and the pricing waitlist all need the plan list and prices, and a payment provider with EU VAT handling (for example Stripe with Stripe Tax, Paddle or Lemon Squeezy as merchant of record). Which provider, which prices (monthly and annual), and which features are Pro-only at launch? ADR 0017 already rules that nothing free today becomes paid. *(task: Commercial foundation › Plans and entitlements; Market and growth › plan pricing, referrals, pricing validation; asked by: Coding Agent)*
  - Answer:
- [ ] **Print-on-demand partner.** Ordering printed posters needs a print partner with an API (for example Gelato or Prodigi) and an account. Which one, and which sizes and paper? The poster export itself (vector file in standard sizes) does not wait on this. *(task: Keepsakes › Map poster export (ordering part); asked by: Coding Agent)*
  - Answer:
- [ ] **Travel-club country lists.** Counting by the Travelers' Century Club list needs the club's permission or a licence, and map data that draws the parts it counts on their own. Do you have, or want to request, that permission? *(task: Market and growth › Travel-club country lists; asked by: Coding Agent)*
  - Answer:
- [ ] **Legal texts.** Terms of service and a privacy policy need the legal entity (name, address, registration), the governing law, a contact for data requests and whether a DPO is appointed. Will you supply the texts or the facts for a draft that a lawyer reviews? The GDPR access request flow can follow once the full account export exists. *(task: Accounts and trust › Terms of service, privacy policy and GDPR; asked by: Coding Agent)*
  - Answer:
- [ ] **App store accounts.** Mobile apps need Apple Developer and Google Play accounts and the store listing details. Should this start now that the ledger has shipped, or after the PWA? *(task: Technical foundation › Mobile apps; asked by: Coding Agent)*
  - Answer:
- [ ] **Partnerships.** Partnerships with tax advisers, relocation and employer-of-record firms, and print partners are business work outside the code. Which partners, if any, should the app integrate with or mention? *(task: Market and growth › Partnerships for Teams; asked by: Coding Agent)*
  - Answer:
- [ ] **Recovery targets.** Stated recovery for paying users needs the RPO and RTO you are willing to promise and the platform backup schedule (swirl-cloud). Are 24 hours RPO and 4 hours RTO right? Where should the restore drill run (a scheduled platform job or a manual runbook step)? *(task: Technical foundation › Recovery for paying users; asked by: Coding Agent)*
  - Answer:
- [ ] **Alert rules.** Where should the burn-rate alerts on the service level objectives live: a `PrometheusRule` in `infra/k8s/` (does the platform's Prometheus select rules from application namespaces, and with which labels?) or in swirl-cloud's alerting configuration? Where do alerts go (channel or pager)? Are the proposed objectives right: 99.5% of API requests without a 5xx, and 95% within 500 ms, over 30 days? *(task: Technical foundation › Alerts on the service level objectives; asked by: Coding Agent)*
  - Answer:
- [ ] **World Heritage sites.** Sites are not towns, so the collection needs a way to count them. Which one? (a) Tick sites off a list per country in the passport, stored on the account (exact, a little more to do for the traveler); (b) count a site when a saved town lies within a few kilometers (automatic, but wrong for rural sites and big cities); (c) both, with (b) as a suggestion to confirm. And which data: Wikidata (CC0, includes coordinates) or UNESCO's own list (CC BY-SA 3.0 IGO, needs credit)? *(task: Product features › UNESCO World Heritage sites; asked by: Coding Agent)*
  - Answer:
- [ ] **Organization single sign-on.** Teams single sign-on: OIDC only, or SAML as well? Is a hosted broker (for example WorkOS) acceptable, or must it stay in the app? A data processing agreement needs the legal entity from Legal texts. *(task: Teams tier › Organization single sign-on; asked by: Coding Agent)*
  - Answer:
- [ ] **Public holidays and climate data.** Showing public holidays and typical weather at a destination during a trip needs data the app does not bundle. Holidays: Nager.Date's data (MIT, about 120 countries; fetched by the server and cached, or bundled per release)? Climate normals: a bundled monthly table per country from an open source such as NASA POWER (public domain), coarse but private, or no weather at all? *(task: New ideas › Trips › Holidays and weather; asked by: Coding Agent)*
  - Answer:
- [ ] **Before you go data.** The destination facts (emergency number, driving side, plug types, time zone) come from Wikidata (CC0), but the coding agent's environment cannot reach `query.wikidata.org`, and writing them out by hand for about 200 countries without a source risks a wrong emergency number. Can you (a) allow `query.wikidata.org` in the agent's network settings so a build script fetches and bundles the table, or (b) supply the table (a CSV per country code)? *(task: More ideas › Before you go; asked by: Coding Agent)*
  - Answer:
- [ ] **AI trip planner: where the key lives, and a paid option.** The AI planner (Day planner › AI planner) sends a trip's outline to a model through OpenRouter. Which way first? (a) **Bring your own key, kept in the browser**: the key is typed in Settings, kept on that device only (never sent to our server), and the browser calls `openrouter.ai` directly (one host added to the content security policy); simplest and nothing secret is stored by us, but it is typed again on each device. (b) **Bring your own key, kept on the account**: encrypted at rest (AES-256-GCM with a key from a platform secret) and the server makes the call; works on every device, but the app then holds a secret worth stealing. (c) **Included in a paid plan**: the app's own OpenRouter key on the server, a monthly allowance of plans per traveler (for example 30) and a rate limit, waiting on Paid plans and payments. Recommended: (a) now, (c) once plans exist. Also: which default model (a low-cost one such as a small Llama, Mistral or Gemini Flash, chosen per traveler), and should any OpenAI-compatible address be allowed too (a local Ollama, for example)? An ADR records the choice as a new external dependency. *(task: Day planner › AI planner; asked by: Coding Agent)*
  - Answer:

## Product direction (added 2026-10-04)

TravelMapster is a playful travel atlas; many apps already color visited countries. The niche to own is **the travel record you can rely on and keep**: the cartoon atlas stays, but every visit carries dates, so the app also counts days per country — Schengen 90/180, visa stay limits, tax-residency thresholds — for digital nomads, expats and frequent business travellers. It also turns travels into keepsakes: printed posters and travel books. A Teams tier lets companies track employees' business-travel days for tax and social-security obligations without seeing personal trips.

Differentiators:

1. A fun atlas and a dependable day ledger in one place.
2. History filled automatically from location exports and photos, processed privately.
3. Physical keepsakes from the same map.
4. No third-party map services (existing principle), which makes the privacy promise credible.

### Principles

- [x] **ADR — product principles:** extend the [product principles](docs/features.md#product-principles) to cover the day ledger, keepsakes and paid tiers while keeping the map itself simple (country borders and towns only, no tiles).

### Day ledger (builds on the Ledger tab, [ADR 0010](docs/adr/0010-day-ledger.md))

- [x] A short "a guide, not legal or tax advice" note on the Ledger tab and the evidence report, like the Schengen calculator's ([ADR 0017](docs/adr/0017-product-principles.md)).
- [ ] Email alerts before thresholds and stay limits are reached; alerts are in-app only until email exists (see [Accounts and trust](#accounts-and-trust-added-2026-10-23)), and scheduled checks need the background jobs below. *(waiting: see Needs Input › Transactional email provider)*
- [x] Overseas territories drawn as part of a country on the map (French Guiana, Réunion, Svalbard, Caribbean Netherlands) counted on their own, so they stop counting as Schengen days.
- [x] Automatic import from location-history exports and photo metadata (dates and GPS), processed in the browser and reduced to country and city before upload; the user reviews every visit before it is saved.

### Keepsakes and sharing

- [x] Map poster export: high-resolution vector output in standard sizes and styles with a title.
- [ ] Print-on-demand ordering of posters. *(waiting: see Needs Input › Print-on-demand partner)*
- [ ] Yearly travel recap and a printable travel book from places, notes and photos (builds on travel albums). *(waiting: see Needs Input › Photo storage)*
- [x] Shareable image cards (passport stamps, country count, yearly recap) without exposing private notes.
- [x] Friends: follow public maps, compare countries visited, and plan an itinerary together with edit or view roles.
- [x] Installable offline app (PWA) using the bundled map data.

### Teams tier

- [x] **ADR — Teams:** ([ADR 0022](docs/adr/0022-teams.md)) organization accounts where employees record business trips. Personal trips are never visible to the employer, which sees only business-travel day counts per country.
- [x] Threshold rules per destination for tax and social security, configured by the organization, with alerts to the traveller and the mobility or HR team and reports for their advisers. ([ADR 0029](docs/adr/0029-organizations-and-business-days.md): organizations with roles, invitation links, business trips, employer rules in the Ledger tab, the report with CSV and the audit log.)
- [x] Pre-trip checklist per destination configured by the organization (for example A1 certificate and posted-worker declaration reminders within the EU). ([ADR 0030](docs/adr/0030-pre-trip-checklists.md): business trips, tasks per country with due dates in the trip editor and the trips list; email reminders wait for a sender.)
- [ ] Organization single sign-on and a data processing agreement; roles, the audit log, data export and deletion came with [ADR 0029](docs/adr/0029-organizations-and-business-days.md). *(waiting: see Needs Input › Organization single sign-on)*

### Commercial foundation

- [ ] Plans and entitlements enforced server-side: free atlas; Pro (day ledger, imports, evidence reports, albums, poster exports); Teams per traveller. Payments with EU VAT handling for digital services. *(waiting: see Needs Input › Paid plans and payments)*
- [ ] Photo storage for albums: the app stores no files today, so albums and travel books need S3-compatible object storage with per-plan quotas, server-side resizing, and location metadata stripped from anything shown publicly. *(waiting: see Needs Input › Photo storage)*
- [x] Privacy statement for the ledger: precise coordinates are never stored beyond city level unless the user chooses, and evidence reports are generated only on request.

## Market and growth (added 2026-10-23)

- [ ] Refresh the [competitive review](docs/competitive-review.md) by 2027-04-26 (every six months). *(blocked: not due before 2027-04-01)*

The field splits into scratch-map atlases (Been, Visited, Skratch), travel journals (Polarsteps, Journi), trip planners (Wanderlog, TripIt) and day-tracking tools for tax residency (Monaeo and similar). Atlases are free and crowded, journals depend on phone tracking, and day trackers are dry, costly and built for advisers. TravelMapster's opening is the overlap: the atlas wins the user for free, the ledger earns the subscription, and keepsakes pay one-off. Growth should come from things people share or search for, not from ads or third-party trackers.

- [x] Competitive review in `docs/`: features, pricing and privacy stance of the main atlas, journal, planner and day-tracking apps, refreshed every six months, with the gaps TravelMapster targets.
- [x] Presentation website: a full page that presents what TravelMapster does and each of its features (atlas, places and visits, journeys, trips, passport, day ledger, Schengen calculator, sharing), shown to visitors before the app instead of the sign-up panel over the demo map. Update [ADR 0011](docs/adr/0011-public-pages.md), where `/` stays the app.
- [ ] Plan pricing on the landing page once paid plans exist: it shows the free plan and keepsakes as coming soon today, without prices ([ADR 0011](docs/adr/0011-public-pages.md)). *(waiting: see Needs Input › Paid plans and payments)*
- [x] Public maps worth sharing: opt-in indexing (shared maps are sent with `noindex` and left out of the sitemap until then), an Open Graph preview image of the user's map, and a "make your own map" call to action.
- [ ] Travel-club country lists (such as the Travelers' Century Club's) as a choice for counting, beside the UN and full-map lists ([ADR 0015](docs/adr/0015-country-lists.md)): needs the club's permission or a licence, and map data that draws the parts those lists count on their own (states, islands and regions such as Alaska or the Canary Islands). *(waiting: see Needs Input › Travel-club country lists)*
- [ ] Referrals: an invite link that gives both sides a free Pro month or a poster discount. *(waiting: see Needs Input › Paid plans and payments)*
- [x] Localization: extract UI strings and ship French, Spanish, German and Arabic (right-to-left layout), with country names from Natural Earth's localized fields. ([ADR 0031](docs/adr/0031-localization.md): `t()`/`tn()` and marked markup, one catalog per language checked by a test, the language from the browser or Settings, the layout mirrored for Arabic.)
- [ ] Native-speaker review of the French, Spanish, German and Arabic catalogs (`public/locales/*.json`), drafted by the coding agent, before marketing in each language. *(waiting: reviewers for each language)*
- [x] Privacy-respecting product metrics: server-side aggregate counters for the funnel (sign-up, first place, ten places, first ledger use, paid) and retention, with no third-party analytics.
- [ ] Partnerships for Teams: tax advisers, relocation and employer-of-record firms that can resell or recommend the tier; print partners for keepsakes in the EU and North America. *(waiting: see Needs Input › Partnerships)*
- [ ] Pricing validation before launch: a waitlist and survey for Pro and Teams, annual billing first, and an early-supporter price for the first users. *(waiting: see Needs Input › Paid plans and payments)*

## Accounts and trust (added 2026-10-23)

- [x] Guest mode: visitors without an account can pin places and use every feature, with everything saved in the browser's local storage; signing in stays optional. Today a signed-out visitor's changes to the demo map are never saved ([ADR 0011](docs/adr/0011-public-pages.md)), so this needs an ADR.
- [ ] Email address with verification and password reset; today a forgotten password locks the user out for good. Needs a transactional email provider ([ADR](docs/architecture.md#adr-process): new external dependency). *(waiting: see Needs Input › Transactional email provider)*
- [x] Passkeys (WebAuthn) and optional TOTP two-factor sign-in, required for Teams administrators (required of organization managers and admins since [ADR 0029](docs/adr/0029-organizations-and-business-days.md)).
- [x] Full account export as one archive (places, visits, trips, albums, ledger) plus GeoJSON and KML export of places; the "record you can keep" promise depends on it.
- [ ] Terms of service, privacy policy and a GDPR access request flow, published before the first paid plan. *(waiting: see Needs Input › Legal texts)*
- [x] Sign-up abuse protection without third-party captchas (honeypot field and per-IP limits on registration).

## Technical foundation (added 2026-10-23)

- [x] Contract step of the places and visits split, first release ([ADR 0009](docs/adr/0009-places-and-visits.md)): the app no longer reads or writes `markers.travel_date`; a `travelDate` from an old tab or a file becomes a visit in the app.
- [ ] Contract step, second release: a migration that drops the `markers.travel_date` mirror and its three sync triggers and functions (`test/integration/contract.test.js` already runs the app without them). *(blocked: ships only in a release after 1.10.0, once no running release writes the column)*
- [ ] Background jobs in PostgreSQL (`FOR UPDATE SKIP LOCKED` queue) for imports, poster rendering, emails and scheduled threshold alerts, keeping the single service ([ADR 0002](docs/adr/0002-single-service-build-free-frontend.md)). Imports and posters now run in the browser ([ADR 0025](docs/adr/0025-imports-from-photos-and-location-history.md), the poster export), so emails and scheduled alerts are what the queue is for, and both need a sender first. *(waiting: see Needs Input › Transactional email provider)*
- [x] OpenAPI description of the JSON API and a versioning rule, needed before mobile apps or Teams integrations.
- [x] Type checking of server and browser modules with JSDoc and `tsc --noEmit` in CI, without adding a build step.
- [x] Performance budget in CI: page weight, map data payload and Web Vitals on a mid-range phone profile; precompressed (Brotli) map data.
- [ ] Recovery for paying users: stated RPO and RTO, a scheduled restore drill from the platform backup, and a logical dump before risky migrations. *(waiting: see Needs Input › Recovery targets)*
- [x] Service level objectives for availability and API latency, with their queries in the [runbook](docs/operations.md#service-level-objectives), plus business metrics (places saved by source, account exports; evidence reports stay on the device and are not counted).
- [ ] Alerts on the service level objectives (burn-rate rules). *(waiting: see Needs Input › Alert rules)*
- [ ] Mobile apps (Capacitor wrapper of the PWA) only once the ledger ships, for store discovery and optional background location that records the current country on the device, never raw coordinates on the server. *(waiting: see Needs Input › App store accounts)*

## Product features (added 2026-10-23)

Everyday features that make the free atlas worth opening again; the paid work above builds on them.

### Places

- [x] Import from other travel map apps (Been, Visited, Polarsteps exports) with a preview before saving: Polarsteps data exports, and pasted country lists from Been, Visited or any atlas, whose exports have no documented file format.

### Trips

- [x] Plan a trip from a wishlist place, and let planned trip dates become the ledger's planned stays.
- [x] Itinerary map: pins and a route per day, and drag-and-drop to reorder slots and days.
- [x] Multi-destination trips spanning several countries and cities, each with its own dates.
- [x] Completing a trip turns its destinations into visits with the trip's dates, after the user confirms.
- [x] Packing list and budget per trip, with expenses in any currency and a total in the home currency.
- [x] Export an itinerary to a calendar (`.ics`) and as a printable PDF; duplicate a trip as a template.

### Passport and goals

- [x] Richer passport stats: days abroad per year, longest trip, approximate distance travelled and a countries-per-year timeline.
- [x] Yearly goals ("three new countries in 2027") with progress on the passport and a celebration when reached.
- [x] Collections to complete: every capital and every EU country, with their own badges.
- [ ] UNESCO World Heritage sites as a collection, from open data. *(waiting: see Needs Input › World Heritage sites)*
- [x] "On this day" memories of past visits, shown in the app.
- [ ] "On this day" memories in an optional email digest, once email exists (see [Accounts and trust](#accounts-and-trust-added-2026-10-23)). *(waiting: see Needs Input › Transactional email provider)*

### Sharing

- [x] Embeddable public map for blogs and personal sites, read-only and without notes.

## New ideas (added 2026-10-26)

Ideas that follow the product direction: a travel record people rely on for visas and taxes, an atlas worth opening again, and Teams that plan ahead. None needs a new external service unless it says so.

### Day ledger

- [x] Travel history for visa forms: every trip abroad in the last 5 or 10 years (country, entry and exit dates, purpose), as UK, US, Canadian and Australian visa applications ask, printable and as CSV, from the ledger's stays.
- [x] "Where was I on…?": pick any date or range and see the country and town for each day, with the visit behind it; also a quick answer on the Ledger tab.
- [x] Days that do not count: periods under a residence permit or long-stay visa of a country, excluded from that country's stay rules (the Schengen calculator page already says such days do not count, but the ledger counts them). Done: 🪪 Days that do not count in the Ledger tab, saved with the ledger settings (migration 021); stay rules and plans leave those days out, thresholds keep them.
- [x] Travel documents: passports, visas and residence permits with their validity dates, warnings before they expire, and a check of planned trips against the common "valid six months after your stay" rule; numbers are never stored, only names and dates. Done: the Ledger tab's Travel documents (migration 028), with expiry warnings and the trips ahead checked.
- [x] Rule templates: ready-made stay rules and thresholds people commonly need (UK Statutory Residence Test day counts, Schengen-style limits of other countries, 183-day rules), each with its source and the "a guide, not tax advice" note. Done: 📚 From a template beside each add button in the Ledger tab: Türkiye 90/180, the UK residence test's 16, 46 and 183 days, Australia, India, Canada, New Zealand and the treaty 183 days in any 12 months, each with its source.
- [x] US Substantial Presence Test: a weighted threshold over three years (days this year, a third of last year's, a sixth of the year before), a rule kind the ledger cannot express today. Done: built in, among the tax-residency thresholds once the ledger has US days in the last three years.
- [x] Ledger health: point out overlapping visits in countries too far apart for the same day, visits with no end date, and stays abroad with no way back, so the record holds up when it matters. Done: 🩺 Ledger health in the Ledger tab; "no way back" is a stay still marked "still there" after a later visit elsewhere, since days with no visit are not counted anywhere.

### Atlas and places

- [x] Days on the map: an option to color countries by days spent (from the ledger) instead of by status, as a heat map. Done: 🌡️ Days in the legend colors countries in four steps (under a month, 30, 90 and 183 days), with the countries in each step, the days on the country card, and the timeline's year when it is open.
- [x] Regions: states, provinces and regions (Natural Earth admin-1, public domain) as an optional deeper level for the largest countries, counted like countries; mind the map data budget. Done: the passport's 🗺️ States and provinces for the nine countries Natural Earth's 1:50m admin-1 covers, counted from the towns been to; the outlines (159 KB compressed) load only with that section.
- [x] Flight log: flights by airport codes (OurAirports, public domain) drawn as arcs, with distance per year and a rough CO₂ estimate on the passport. Done: the passport's ✈️ Flight log (migration 029, airports built from OurAirports), with distance and CO₂ per year and a replay on the map.
- [x] Merge duplicate places (two pins for the same town, often after imports), keeping every visit. Done: 🔁 Possible duplicates in the Places tab and `POST /api/markers/{id}/merge`, which moves the visits with their ids and history in one transaction.

### Trips

- [x] Shared trip expenses: on a trip planned together, who paid what and who owes whom, in the trip's currency. Done: 🤝 Split costs in the trip editor; each expense can name who paid, split evenly between everyone on the trip.
- [x] Reservations: flights, stays and bookings with times, addresses and confirmation codes in a trip's days, included in the calendar export. Done: 🎫 bookings on each day card, saved in the plan, printed, and timed bookings as their own calendar events; never in the family view or the feed.
- [x] Calendar subscription: a private, revocable feed URL of trips and planned stays for Google, Apple or Outlook calendars. Done: Subscribe in your calendar on the Trips tab; only a hash of the link's token is stored (migration 023).
- [x] Import trips and flights from a calendar file (`.ics`), read in the browser and reviewed like other imports. Done: 📅 Calendar among the Places tab's imports; travel-like events only, the home country left out.
- [ ] Public holidays and typical weather at the destination during a trip. *(waiting: see Needs Input › Public holidays and climate data)*

### Teams

- [x] Forecast in the employer's report: planned business trips counted as planned days, so a rule shows when it would be reached before anyone travels. Done: each rule's forecast in the report and its CSV, from members' dated business trips not over yet.
- [x] Personal and organization API tokens (read-only, revocable, listed in the audit log) for accountants' and HR systems' integrations, on the documented API. Done: personal read-only tokens in Sign-in security (migration 030, ADR 0032); an organization's integration uses a manager's or admin's token, and each report it reads is on the audit log.

### Accounts and trust

- [x] Signed-in devices: the list of active sessions with their browser and last use, and signing out any of them. Done: 💻 Signed-in devices in Sign-in security; only the browser and system names are kept, and sessions are named by a hash.
- [x] Account deletion with a 30-day grace period during which signing in restores everything; deleted for good after it. Done: migration 027; hidden at once, restored by signing in, deleted for good by an hourly sweep after 30 days.
- [x] Security activity: sign-ins, new passkeys and two-step changes listed in Sign-in security, so a traveler notices an intruder. Done: 🛡️ Recent activity in Sign-in security, with password changes too, kept 50 deep and in the account export.

### Accessibility

- [x] A list view of the map: every country and its status in a table that screen-reader and keyboard users can browse and mark, as an equal alternative to clicking the map. Done: "Countries as a list" from the second skip link and the Places tab, with a filter and a status per country.

## More ideas (added 2026-10-31)

Small, everyday things travelers ask for, built on data the app already has or a small bundled table. None needs a new external service, and none should grow beyond what its line says.

### Atlas

- [x] "I'm here" check-in: one tap reads the browser's location once, finds the country and town from the map data in the browser, and records today as a visit (or extends the ongoing one); the position itself is never sent or stored. Keeps the ledger right with no typing. Done: 📍 I'm here on the Explore tab, asking before it records; a second check-in the same day changes nothing.
- [x] Copy my flags: the visited countries as a line of flag emoji (🇫🇷🇯🇵🇲🇦…) with the count, to paste into a social bio or a message. Done: 📋 Copy my flags under the passport's stamps.
- [x] How much of the world: the share of the world's land area and population in the countries visited, beside the country count on the passport (areas from the map shapes, populations already bundled). Done: two passport tiles, over every country and territory on the map.
- [x] One border away: countries not yet visited that border ones already visited, as easy next trips in the Explore tab (neighbors worked out once when the map data is built). Done: worked out once in the browser from the shapes' shared border vertices instead, so the map data stays as it is.
- [x] Long time no see: countries and towns last visited five or more years ago, as a gentle "go back" list in the Explore tab, from the visit dates. Done: 👋 Long time no see on the Explore tab, countries with their towns and the year of the last visit.
- [x] Travel streak: consecutive years with a new country, and with any trip abroad, on the passport, with the current and the best streak. Done: 🔥 and 🧳 tiles under On the road (the abroad streak once a home country is set), and the best streaks with their years.

### Trips

- [x] Countdown to the next trip ("Lisbon in 12 days") in the Explore tab and on the passport, and as a share card. Done: the card shows the days to go and the countries' flags only, as the other share cards promise no places or dates.
- [x] Travel companions: names of who came along on a visit or trip (names only, no accounts), and the map filtered to one of them ("everywhere I've been with Sam"). Done for visits (migration 025), with the Who with filter in Places shared with the map; trips carry no names of their own (a trip planned together already lists the people sharing it), so add who came along to the visits a trip records.
- [x] Packing list templates: save a list as a named template (beach, city, business, ski) and start a new trip's list from one. Done: ready-made templates for the basics, the beach, a city, business and skiing, and up to 20 of the traveler's own saved on the account (migration 024), from the trip's packing list.
- [ ] Before you go: emergency number, driving side, plug types and the time difference on each destination of a trip, from a small table bundled from Wikidata (CC0). *(waiting: see Needs Input › Before you go data)*
- [x] Family view of a trip: a private, revocable read-only link to a trip's days and stops (no notes, no bookings), so family knows where the traveler is this week without an account. Done: 👪 Family view in the trip editor (migration 026), and the read-only page at `/family/<token>` with where the traveler is today.

### Comfort

- [x] Theme in Settings: follow the system, light or dark, for people whose system theme does not suit the map. Done: "Light or dark" in Settings, kept in the browser and applied before the page shows.
- [x] Kilometers or miles in Settings for distances on the passport and trips, following the language at first. Done: "Distances in" in Settings, kept in the browser; trips show no distances today, so the passport's is the one that follows it.
- [x] Keyboard shortcuts: `?` lists them (`/` search, Escape and the timeline's keys today), with a few more: `T` timeline, `D` days on the map, `[` to fold the panel. Done: all in `shortcuts.js`, waiting while the traveler types or a dialog is open.

## Ideas (added 2026-11-14)

Next small steps on what shipped lately: the flight log, the states and provinces, trips planned together. Each uses data the app already has, and none should grow beyond what its line says.

### Flights and regions

- [x] Paste your flights: add many at once to the flight log from pasted lines such as "2026-05-01 LIS KIX TP1352" or a CSV with date, from and to columns (as airline and tracking apps export), with a preview of what will be added and what was not understood. Done: 📥 Paste flights in the flight log, read in the browser (`flight-paste.js`) and added with `POST /api/flights/import`.
- [x] Visited states on the map: when zoomed into one of the nine countries with states and provinces, the ones with a town been to are tinted, the rest outlined, from the outlines the passport already loads. Done: the map's regions layers from zoom 4 (`regions-layer.js`), sharing the outlines the passport loads (`regions-data.js`).
- [x] A year in flights, as a picture: the passport's share cards gain one for the flight log (flights, distance and the longest flight of a year), like the countdown card. Done: 📸 {year} in flights in the flight log, through the passport's share cards (`flightsCard()` in `share-cards.js`).

### Atlas and trips

- [x] Firsts: the year each continent was first set foot on, and the first country of each, as a short timeline on the passport, from the visit dates. Done: 🥇 Firsts on the passport, one line per continent with its year and country; the first country of each continent is that line's.
- [x] Towns next door: on a town's card, the largest towns within 50 km not yet been to, from the bundled towns, as easy day trips to add to the wishlist. Done: 🚶 Towns next door on the card of a town been to, from `townsAround()` in `towns.js`.
- [x] Share a trip from a phone: the trip's "copy as text" also opens the phone's share sheet where the browser has one (Web Share), with the same text and no confirmation codes. Done: the trip's button reads 📤 Share where the browser has a share sheet, and copies otherwise (`shareText()` in `ui.js`).

### Everyday touches (added 2026-11-15)

- [x] Budget per day and per person: the trip's budget shows what was spent per day of the trip, and per person on a trip planned together, beside the total. Done: the budget's per-day figure beside the total; per person was already each one's share in 🤝 Split costs.
- [x] Packing at a glance: an upcoming trip's card in the trips list shows how much of its packing list is packed ("🎒 12 of 20"), as it shows the business checklist. Done: 🎒 on the card of a trip still ahead (`packingBadge()` in `trip-extras.js`).
- [x] Wishes nearest you: on the Places tab, a "Near me" sort reads the browser's location once (as checking in does, never stored or sent) and lists the wishlist places nearest first, with their distance. Done: "Nearest to me (wishlist)" in the Places sort, through `here.js`, shared with checking in.
- [x] Flights in the year's recap: the passport's yearly recap picture adds the year's flights and distance when the flight log has any. Done: a ✈️ line on the recap picture, with the airports shared through `airports-data.js`.
- [x] Share my wishlist: the Places tab's wishlist as a plain list ("🇯🇵 Tokyo, Japan · best in April…") through the phone's share sheet, or copied elsewhere, to send to a friend planning with you. Done: 📤 Share / 📋 Copy my wishlist on the Places tab (`wishlistText()` in `details.js`).
- [x] Flight favourites: the flight log names the most flown route and the airport most used, with their counts. Done: the most flown route and the busiest airport under the flight log's totals.
- [x] Flights as a spreadsheet: the flight log downloads as CSV (date, from, to, flight number, distance), which the paste reads back. Done: ⬇️ CSV in the flight log (`flightsCsv()`), read back by 📥 Paste flights.
- [x] Days to go on trip cards: an upcoming trip's card says "in 12 days", and "under way" during it. Done: ⏳ on trip cards, from `tripTiming()` in `itinerary.js`, which the countdown shares.
- [x] Undo a removed flight: removing a flight from the log offers Undo in its toast, as removing a place does. Done: `restoreFlight()` in `passport-flights.js` adds it back.
- [x] Copy a confirmation code: on a day card, tapping a booking's confirmation code copies it, for the check-in desk or an airline's app. Done: 📋 code button in `trip-bookings.js`.
- [x] Untick a packing list: one button clears every tick, to pack the same list for the way home or the next trip. Done: ↺ Untick all in `packingSection()`.
- [x] Flights of one year: with flights in more than one year, the flight log's list narrows to the year picked. Done: `flightsOfYear()` in `flight-log.js` and the Show picker in `passport-flights.js`.
- [x] Edit a flight: a typo in a logged flight is fixed in place instead of removed and typed again. Done: `PUT /api/flights/:id` (`update()` in `src/flights.js`) and ✏️ in the flight log.
- [x] Directions to a booking: a booking's address opens a map search for it, for the way there on the day. Done: OpenStreetMap search link in `trip-bookings.js`.
- [x] The way back: a flight offers its return, the add form filled with the same airports the other way round, waiting for its day. Done: ↩️ `fillWayBack()` in `passport-flights.js`.
- [x] A trip's expenses as a spreadsheet: the budget downloads as CSV, converted with the rates given, for claiming or sharing costs. Done: `budgetCsv()` in `trip-budget.js` and ⬇️ CSV in the budget.
- [x] The longest flight: the flight log names it with its distance. Done: in the favourites line of `passport-flights.js`.
- [x] Move a booking to another day: a rebooked flight or a hotel changed moves from its form instead of being typed again. Done: the Day picker of the booking form and `moveBooking()` in `bookings.js`.

## Day planner (added 2026-11-15)

From "where" to "what, in which order, at what pace". Today a trip has free-text slots pre-filled once from Wikivoyage, and the map draws a route between stops only. These steps turn a stop's sights into a day-by-day program that does not double back, at the pace the traveler wants, with or without AI. They keep the principles: no map service or routing API (distances are straight lines on the bundled data, with a stated walking factor), only public sights get coordinates (never where the traveler was), and the AI is opt-in, with the traveler's own key unless a paid plan includes it. Each line is one shippable step, in order.

### Spots

- [ ] **ADR — spots and the planner**: a spot is a public place to see (a museum, a viewpoint, a restaurant) kept on a trip's stop with its coordinates, which does not break the rule that a traveler's own locations are stored at city level only; record that the planner orders spots by straight-line distance with no routing service, and what the AI step sends and to whom.
- [ ] Spots to see on each stop: a list of up to 60 named spots (see, do, eat, drink, a free-text note, an optional ⭐ must-see), saved with the trip like bookings, in the export and shared with the people planning together. Added from the stop's Wikivoyage listings (which carry `lat` and `long` fields that `parseWikivoyageListings()` ignores today), from a wishlist place in that town, or typed by name and placed with a tap on the map.
- [ ] Spots on the itinerary map: the open day's spots as numbered pins in their order and the others as small dots, at the zoom where towns already show; tapping one opens its line in the day.
- [ ] Wikivoyage in the traveler's language: ideas and spots from fr, es or de.wikivoyage.org when the interface is in that language and the page exists there, falling back to English for a language or page without an edition, with the attribution naming the edition used.

### Daily program

- [ ] Pace: each trip (and a default in Settings) has one of three paces, which set how many spots fit a day and how far it walks: **🌿 Unhurried** (2–3 spots, a long lunch, about 5 km), **🧭 Balanced** (4–5 spots, about 10 km) and **⚡ Whirlwind** (6–8 spots, about 15 km). Arrival and departure days take half; a day marked 😴 free stays empty.
- [ ] Plan my days: one button spreads a stop's spots over its days, nearest together (so a neighbourhood is done in one day and never crossed back to), must-sees first, as many as the pace allows; leftovers stay in a "Didn't fit" list rather than being dropped. Each day is then ordered as one path that does not go past the same place twice (nearest neighbour, then 2-opt on straight-line distance), sights in the morning and afternoon and food and drink in the evening. Shown as a preview to keep or discard, and a pure `day-planner.js` module unit tested on known layouts.
- [ ] Anchored by bookings: a booking with a time (a museum slot, a dinner table) keeps its time and slot, and the day's path is ordered around it; a stay picked as one of the stop's spots starts and ends each day's path.
- [ ] Walking between spots: each day shows its legs and total ("12 min walk, 0.9 km", "about 8 km today"), straight-line distance times 1.3 at 4.5 km/h as the line states, warning when a leg is long enough for transit (over 3 km) and when a day walks well over its pace.
- [ ] Reorder one day: 🔀 orders a single day again after a spot was added or moved by hand, keeping its anchored bookings, without touching the other days.
- [ ] Take the day with you: a day's path as a GPX file (spots as waypoints, in order) for offline map apps such as Organic Maps or OsmAnd, and each spot as a link to an OpenStreetMap search, as bookings already are.

### Suggestions without AI

- [ ] Interests: a few chips on the trip (food, museums, outdoors, nightlife, with children, step-free) that weigh which Wikivoyage listings Plan my days picks first, and that the AI planner reads too.
- [ ] More near your path: under a planned day, the Wikivoyage listings not yet added that lie closest to that day's path (within about 500 m), one tap to add them, so a gap in the day fills with what is on the way.
- [ ] A day trip for long stays: on a stop of four days or more, suggest one of its towns next door (`townsAround()`, the largest within 50 km) as a whole day, with its own Wikivoyage spots.

### AI planner

- [ ] AI key in Settings: an OpenRouter key and a model picked from a short list, with a "Test the key" button and a plain statement of what is sent: the destination, dates, pace, interests, the spots already chosen and the bookings' kinds and times, never confirmation codes, notes, companions' names or the traveler's own places. Off until the traveler turns it on. *(waiting: see Needs Input › AI trip planner)*
- [ ] ✨ Plan with AI: the same preview as Plan my days, from a model asked for strict JSON (days, slots, spots with names, kinds, coordinates and one line each), checked before it is shown: unknown fields dropped, at most the pace's spots per day, coordinates within about 30 km of the stop or the spot kept without a pin, then ordered by the same path code so the route never doubles back. Marked "Suggested by AI: check opening times before you go". *(waiting: see Needs Input › AI trip planner)*
- [ ] Adjust a day with AI: a one-line request on a day ("less walking", "add a rooftop bar", "it will rain") answered with that day changed, shown as a before and after to keep or discard. *(waiting: see Needs Input › AI trip planner)*
- [ ] AI included in a paid plan: the server calls OpenRouter with the app's own key for travelers on a plan that includes it, within a monthly allowance and a rate limit, counting uses but never storing prompts or answers. *(waiting: see Needs Input › AI trip planner, Paid plans and payments)*
