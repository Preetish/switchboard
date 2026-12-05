# Changelog

Notable changes to Switchboard. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- The Setup page has a Download YAML button that exports the current reps,
  teams, forms, and rules as a `switchboard.yaml` with rules written inline.
  Admins can also save a whole config as JSON to
  `POST /api/admin/config/apply`, which runs the same checks as
  `config:check` and applies it only when every check passes.
- Reps and teams are editable on the Setup page (name, email, time zone,
  working hours, team membership, weight, weekly cap, and pause) and saved
  with one button only when the whole config passes its checks. A new rep
  can be picked from your HubSpot owners so the email matches HubSpot;
  typing an email by hand still works.
- Each form's rules are editable on the Setup page as sentences ("When
  country is any of Germany, Austria then route to team DACH, take turns"),
  reordered by dragging, with the fallback fixed as the last row. Rules the
  sentence can't express, such as regular expressions, stay as written and
  change only in `switchboard.yaml`.
- A simulator beside the rules on the Setup page routes a test lead (form
  answers, HubSpot owner, and UTM fields) through the rules as edited and says
  where it goes and why, without saving anything or creating a lead. Save
  changes now opens a review of what changes, in words and as a YAML diff,
  before anything is applied, and Roll back undoes the last save.
- Forms are editable on the Setup page: name, submit button label, self serve
  URL, and the field list. Fields can be added, removed, and reordered, and
  each field's label, key, type, required setting, help text, and dropdown
  options can be changed. The default theme and each form's theme (accent
  color, page background, corner radius, color scheme, layout, and font) are
  editable too. These edits save with the same review and apply flow as reps,
  teams, and rules. The form previews show the saved form, not unsaved edits.
- The Setup page has a template gallery to start from: B2B SaaS demo, Territory
  split, Paid campaign fast lane, and Blank. A template fills the editors with
  placeholder reps, one form, and its rules, and asks before replacing a draft
  that already has reps, teams, rules, or forms. Nothing is applied until you
  swap each placeholder for a real rep (a HubSpot owner, or typed by hand) and
  save through the usual review.
- Each form on the Setup page has a switch to set the HubSpot contact owner to
  the routed rep (`setHubspotOwner` in `switchboard.yaml`). It is off unless
  you turn it on, and forms started from a template have it on. When it is on
  and a lead is routed to a rep who is a HubSpot owner, that rep becomes the
  owner of the lead's contact. Otherwise the contact keeps its current owner,
  and the lead is never held up.

### Changed

- The demo form now asks for a Company name between Work email and Company
  size, and a submission's company value is written to the HubSpot contact's
  `company` property when HubSpot is connected.
- The home page, the README, and the docs now describe setting Switchboard up
  on the Setup page: connect HubSpot, pick reps, write rules as sentences,
  try a test lead in the simulator, and apply. They describe
  `switchboard.yaml` as the format underneath that you can download, review,
  and keep in git, and they explain when applying the file or loading the
  demo replaces Setup page changes. The Setup page screenshot now shows the
  rule builder beside the simulator, and `scripts/screenshots.mjs` works with
  the form's country dropdown again.
- The home page demo section no longer carries the "Live demo workspace"
  kicker, and the section and its form now offset anchor jumps for the
  floating navbar like the other sections, so the heading and the form are
  no longer hidden underneath it.
- The rule builder reads "is more than" (`gt`) and "is at most" (`lte`) on
  number fields as sentences, so the demo's company size rules ("Company size
  is at most 1", "Company size is more than 1") no longer show as advanced
  rules. Saving them writes back the same `gt` and `lte` conditions.

## [0.2.1] — 2026-11-01

### Changed

- The How-it-works visuals play one step at a time instead of all three
  looping together. A step plays once, when it is on screen and the step
  before it has finished, then stays on its finished state; steps waiting
  their turn are dimmed. Without JavaScript or with reduced motion, all
  three show their finished state.

## [0.2.0] — 2026-11-01

The launch release. It also collects the changes shipped in 0.1.3 to 0.1.11.

### Added

- `HOME_PAGE_INDEXABLE=true` lets search engines index the home page.
  Forms and admin pages stay noindex, and the default is unchanged.
- `UMAMI_WEBSITE_ID` (and optional `UMAMI_SCRIPT_URL`) adds cookie-free
  Umami page-view analytics to the home page.
- A new logo: an S drawn as a patch cable between two jacks. It is the
  browser icon, the Apple touch icon and the link-preview image.

- The home page has link previews: Open Graph and Twitter card tags with
  a 1200x630 image, so a shared link shows the product instead of a blank
  card. The image URL is built from `APP_BASE_URL`. Hosted form pages keep
  their own titles and carry no Switchboard image.
- The README opens with a short clip of a lead picking a time and booking.

### Changed

- The hero replay shows all four demo rules a 400-person company in
  Canada passes through, including DACH region, instead of three.

- The hero replay's last step, "Meeting booked", now shows its check mark
  when the replay finishes (and in the reduced-motion view), instead of
  staying in the pending state.

- The demo form now uses full country names instead of two-letter codes,
  and the example DACH rule matches on those names.
- The demo form now lists 15 countries (United States, Canada, United
  Kingdom, Germany, Austria, Switzerland, France, Netherlands, Ireland,
  Spain, Italy, Australia, India, Japan, and Other), so visitors can try
  the dropdown's search box.
- Select fields on the lead form (hosted and embedded) are now a custom
  dropdown instead of the native picker, so they look the same on every
  device. Lists with more than 10 options get a search box; shorter
  ones support type-ahead. The dropdown follows the ARIA listbox
  pattern with full keyboard support, and in the embed it opens in
  flow so the iframe grows instead of clipping it. Form fields are
  also taller (at least 44px) and easier to tap.
- The live demo form on the home page no longer sits inside a second
  padded frame: the panel chrome is gone, so the form's own card is
  the only frame and the fields get the full section width, most
  visibly on phones.

- The home page is dark by design in both OS schemes, with Instrument
  Sans display type, a clearer headline and lede, a one-line proof
  strip, and header/footer content aligned to the same column as the
  sections.
- The hero visual is now a staged replay of one lead's trip through
  the board (submitted, rules evaluated, round-robin, booked) using
  the demo rules; the live form moved to its own "Try the board"
  section lower on the page.
- Each How-it-works step now carries a small looping animation in the
  same canvas language: a form qualifying, a round-robin landing, a
  slot being booked.
- New "On your site" section in marketer language (Webflow, Framer,
  WordPress, Contentful; three plain setup steps), and the self-host
  section now leads with ownership instead of a Docker command, with
  the guide one click away on GitHub.
- Copy pass: the "On your site" steps gained titles and small product
  details, the rules section and statement now state facts plainly
  instead of slogans, and the live-form section is headed "Try the
  demo" and says what happens on submit.
- The public form's "Delete my data" control now appears only after a
  submission (on the outcome screens), not on the entry form where a
  lead has nothing to delete yet. The erasure flow is unchanged.
- The instance home page is now a real front door: the live form
  embedded on the page with the standard embed snippet, the routing
  rules shown on a dark band, and a self-host section. Design standard
  updated with the home page's exceptions (docs/design.md).
- The home page drops its navbar "Sign in" link (a public page does not
  need it; the footer link now points at /login).

### Fixed

- The Docker image no longer reports unhealthy. Docker sets `HOSTNAME` to
  the container ID, so the app listened only on the container's network
  address and the built-in health check on 127.0.0.1 never connected. The
  image now sets `HOSTNAME=0.0.0.0`. The site worked either way; only
  `docker compose ps` and anything watching container health saw the
  difference.

## [0.1.2] — 2026-10-30

### Fixed

- The published Docker image could not boot: `next.config.ts` made Next
  require TypeScript at server start, but the image prunes devDependencies,
  and pg-boss's telemetry import needs `@opentelemetry/api`, which was only
  a peer dependency and did not survive the prune either. The config is now
  plain JavaScript (`next.config.mjs`) and `@opentelemetry/api` is a direct
  dependency of the web app.
- Form text fields (public form and admin) no longer draw a hard accent
  outline around the whole field on focus: browsers apply `:focus-visible`
  to text inputs even on mouse clicks, so the ring read as a stray border.
  Focus now shows as a soft ring with an accent border.

### Added

- A `self_serve_link` rule can carry a `message`, shown on the self-serve
  page in place of the default text, so a lead who is not routed to a rep
  can be told why (for example, a one-person company).

### Changed

- The demo rule set (`examples/rules.example.yaml`) is tuned so visitors
  actually reach the calendar: a company of one goes self-serve with an
  explanation, and any larger company is routed to a rep (the old
  500-employee threshold first sent most test submissions to self-serve).

## [0.1.1] — 2026-10-29

### Fixed

- Admin sign-in no longer hangs when the server is started with `HOSTNAME`
  unset (the "without Docker" path): the server passed its 0.0.0.0 bind
  address to Next as the app's hostname, and Auth.js's internal sign-in
  request to that address never answered. The bind address is still used
  for listening, but Next now hears "localhost" for a bind-all address.
  Covered by a new browser test that signs in through the login form.
- The consent checkbox's keyboard focus ring now outlines just the
  checkbox instead of the whole consent sentence, and no longer appears
  on mouse clicks.

## [0.1.0] — 2026-10-13

The first public release: qualify a form submission, route it to the right
rep, and book the meeting on that rep's calendar from the same page.

### Added

- Hosted forms (`/f/<slug>`) and a 1.5 KB embed snippet.
- Rules engine: YAML rules over form answers and HubSpot data, first match
  wins, with case-insensitive comparisons and a full routing trace.
- Teams with smooth weighted round robin, weekly capacity, pause switches,
  and an existing-owner strategy.
- Inline booking on the routed rep's own Google Calendar, with Meet links,
  slot holds, and an overlap-proof booking constraint.
- HubSpot: owner-based routing, contact write-back, meeting logging.
- Speed-to-lead alerts to Slack or email.
- Routing log with search and CSV export; Setup and Integrations pages.
- `switchboard.yaml` for reps, teams, forms, and rules, with
  `config:check` / `config:apply`.
- One-command `docker compose up` with generated secrets, a published image
  on GHCR, and a healthcheck.
- Privacy: consent fields, verified self-service data deletion, admin
  erasure.
- Abuse protection: rate limits keyed on the real client address, honeypot,
  disposable-email check, optional Cloudflare Turnstile.
- Attribution: the embed captures UTM parameters, ad click IDs (`gclid`,
  `gbraid`, `wbraid`, `fbclid`, `msclkid`, `li_fat_id`, `ttclid`, `twclid`),
  the referrer, and the landing page from your site. With consent it also
  keeps first touch for 90 days and reads `_ga`, `_fbp`, `_fbc`, `_gcl_aw`,
  and `hubspotutk`. Direct links to `/f/<slug>` keep their UTMs too.
- Rules can route on `attribution.*`; the routing log shows each lead's
  source, the CSV export has attribution columns, and `hubspot.properties`
  writes attribution to HubSpot contacts.
- Themes: `theme` in `switchboard.yaml` (org-wide and per form) sets the
  accent, corner radius, font (with a stylesheet URL), light/dark/auto, a
  borderless `plain` layout, and the background. Embed snippets can override
  them with `data-switchboard-accent`, `-scheme`, `-layout`, `-radius`, and
  `-background`. Button text and accent-colored text stay readable.
- `customCss` in `switchboard.yaml`, with stable `sb-*` class names to target.
- Live, non-submitting previews of each form on the Setup page.
- CORS on the public endpoints and a guide to building your own form on the
  API.
- Conversion events on the host page: `switchboard_submitted` and
  `switchboard_booked` in `window.dataLayer`, plus matching DOM events.

[Unreleased]: https://github.com/Preetish/switchboard/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/Preetish/switchboard/releases/tag/v0.2.1
[0.2.0]: https://github.com/Preetish/switchboard/releases/tag/v0.2.0
[0.1.0]: https://github.com/Preetish/switchboard/releases/tag/v0.1.0
