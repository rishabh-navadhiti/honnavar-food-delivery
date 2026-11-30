# Project state and handover

Last updated 2026-11-30. This is the document to read first when taking over the project.

## What this is

A proof of concept for a bilingual (Kannada / English) hyperlocal food-delivery platform for
Honnavar, Uttara Kannada. One Next.js codebase serves four surfaces: customer, food partner,
delivery agent and admin. It was built in four weeks with GitHub Spec Kit as a spec-driven process
and AI-assisted implementation, as a client demo and as a showcase of that process.

It is a demo. Nothing in it moves money, sends a message, or talks to a government registry. Every
such boundary is an adapter with a labelled stand-in (see "What is real and what is not").

- Live demo: https://honnavar-food-delivery.vercel.app (Vercel, Singapore) on Neon Postgres.
- Product requirements: the short PRD in `docs/prd/` (what the POC was built from) and the full
  requirements document from NavaDhiti (ask the project owner for the Google Doc link); the
  differences between them and the POC are summarised in "What a live app needs".
- Process artefacts: `.specify/memory/constitution.md` (principles), `specs/00N-*/` (spec, plan,
  research, data model, contracts, tasks per feature).

## Features shipped (on `main`)

| Feature | Branch / spec | What it delivers |
|---|---|---|
| 001 Platform core | `specs/001-platform-core` | Four surfaces with phone + OTP sign-in (stand-in code), admin onboarding of partners and agents with status (pending / active / suspended) and a verification reference, partner menu editor (categories, dishes, prices, availability, photos), opening hours with a "temporarily closed" override, customer browse / search / filter (type, veg, open now), bilingual interface and content with fallback markers, demo seed catalogue of 11 real Honnavar eateries, 81 dishes and 92 images, one-command demo reset |
| 002 Ordering | `specs/002-ordering` | Cart (one kitchen at a time, cookie-held, re-priced server-side), saved addresses with a map pin, reverse-geocoded text, landmark, rider note and a recorded voice note, checkout with cash on delivery or a UPI stand-in, order lifecycle placed → accepted → preparing → ready → picked up → delivered plus rejected and cancelled, with every transition recorded with its actor, partner new-order alert (tone + banner), accept / reject with reasons, day view, admin dispatch board with assign / reassign / cancel and full history, agent pickup and delivery with cash confirmation and "open in maps", customer live timeline and static map, in-app message log in place of SMS / WhatsApp, order history and reorder, automatic rejection of unanswered orders after a window, seven seeded orders in every state |
| 003 Visual refresh | `specs/003-visual-refresh` | The "Coast" design system (tokens, Anek Kannada for both scripts, Lucide icons, custom veg marks, map pins and empty states), restyled screens on all four surfaces, three-tab customer navigation with a floating cart button and a kitchen-page cart bar, search suggestions, compact kitchen header, loading / empty / not-found states, automated layout checks (no sideways scroll, 48 px hit areas, one bar top and bottom) and a screenshot capture command, followed by a density pass |

Not on `main`: feature 004 (settlement summaries and installable app) has a spec and plan on the
`004-settlement` branch, with clarifications answered under the subscription money model of the
full requirements document. No implementation was started.

## How it is built

- Next.js 16 App Router with React Server Components, TypeScript strict, Tailwind 4.
- PostgreSQL 17 (Neon 18 in production) through Drizzle ORM; versioned SQL migrations in
  `drizzle/`. Images and voice notes are stored in the database as WebP / audio bytes and served
  by routes, so there is no object storage.
- Zod validation at every boundary; server actions are thin wrappers over services in
  `src/features/*/services/`, which never import Next.js and are tested directly.
- next-intl with one message file per language (623 keys each, parity enforced by a test), locale in
  a cookie, no URL prefix.
- Leaflet + OpenStreetMap tiles; Nominatim for map search and reverse geocoding behind an adapter.
- Cross-role updates by 10-second polling while a tab is visible. No websockets, no background
  jobs, no cron: time-based rules (auto-rejection) are applied lazily on the next read.
- Tests: 58 unit and 30 integration test files (Vitest, integration against a real Postgres), 23
  Playwright e2e specs including a four-browser order-lifecycle run and layout checks. The full
  gate is lint, typecheck, unit + integration, build, e2e; it was green at every merge.
- Deployed by pushing to `main` (Vercel Git integration); see README "Deploying".

Demo accounts, the fixed OTP and the reset command are in the README. Every sign-in screen lists
its demo accounts.

## What is real and what is not

`docs/poc-scope.md` is the authoritative table. In short:

Real (fully implemented against the database): browse / search / filter; partner menus, prices,
availability and hours; admin onboarding; cart, addresses, checkout; the whole order lifecycle and
its history; manual dispatch; cash-on-delivery confirmation by the agent; map search and address
lookup (OpenStreetMap); the bilingual interface and content; demo reset.

Stand-ins (deterministic, labelled `STAND-IN` in code, no external system touched):
- OTP: no SMS, the code is always the configured demo code.
- UPI payment: a demo confirmation sheet that always succeeds; nothing is charged.
- SMS / WhatsApp updates: an in-app message log instead of outbound messages.
- Partner verification (FSSAI / hygiene): the admin records a reference; no registry lookup.
- Tracker map: static pins for kitchen and delivery address; no live GPS.
- Expected delivery time: kitchen preparation minutes plus a flat delivery-minutes setting.
- New-order alert: an in-app tone while a partner screen is open; no push notification.
- Landmark voice note: recorded and played back; never transcribed.

Out of scope in the POC: ratings, Kannada voice prompts, settlement and payouts, live GPS, push
notifications, offline mode, scheduled or standing orders, coupons and loyalty, in-app chat, the
WhatsApp / phone ordering channel, a native app (the web app is mobile-first; PWA install was
specified in 004 but not built).

## Known gaps and quirks

- Auto-rejection: an unanswered order is rejected automatically ten minutes after placing, with
  no human escalation. The full requirements document wants an operator to look at every one.
- The seeded "new" order (#1001) therefore rejects itself ten minutes after a demo reset.
- Nominatim is the public instance: one request per second, no search-as-you-type. Production
  needs a self-hosted geocoder or the platform's own address book.
- A demo reset also restores kitchen opening hours; the partner demo kitchen (Karavali Shailiya
  Mane Oota) is seeded lunch-only.
- Kannada interface text was drafted by models and adjudicated across three of them with a
  glossary; it has not had a native-speaker review (`src/shared/i18n/messages/machine-drafted.json`
  lists the drafted keys).
- One task from 003 (comparing every screen to the design mockups) was skipped by choice.

## What a live app needs

The full requirements document describes a product with a different commercial model from the
short PRD the POC was built against: subscription instead of commission, the platform never
holding money, WhatsApp and a phone line as first-class ordering channels, one rider pool carrying
non-food jobs, and a named town operator. None of that changes what the POC demonstrates, but it
decides what to build next. In rough priority:

1. Real integrations behind the existing adapters: OTP delivery (WhatsApp first, SMS fallback),
   notifications (WhatsApp utility templates, push, SMS), payment as UPI deep links to the
   merchant's own VPA with two-sided confirmation, FSSAI verification.
2. Settlement and cash: rider float with a cap, cash handover to merchants or the operator, daily
   reconciliation, subscription dues. The 004 spec and plan are a starting point.
3. The verified address book: landmark + ward picker, rider confirms the true location on first
   delivery, later orders resolve to it. The requirements document calls this the platform's moat.
4. Operator workflows: escalation of unanswered orders before any automatic rejection, placing an
   order for a caller, dispute desk, licence-expiry watch.
5. Dispatch: rule-based rider offers with accept / skip instead of admin assignment; prep time
   declared at accept; a delivery window instead of a clock time.
6. Product details: proof of delivery on cash orders (code or photo), nightly availability reset,
   repeat / standing orders, ratings routed to the operator, distance-banded delivery fee.
7. Platform concerns: authentication hardening (rate limits, token lifetimes), DPDP consent and
   erasure, gig-worker audit trail, backups with rehearsed restore, observability, multi-town
   tenancy if a second town is intended, a native or PWA mobile build with size budgets, offline
   tolerance for the merchant and rider apps.

The requirements document's technical tab proposes a different production stack (Fastify API,
React Native apps, Vite console, Python workers, one VM). What carries over from the POC
regardless: the Spec Kit process and constitution, the order state machine, the Drizzle schema
and migrations, Zod schemas, the seed catalogue and images, the Kannada glossary and message
files, the e2e scenarios, and the design system.

## Working on it

1. Read the constitution, then the latest spec's `spec.md`, `plan.md` and `tasks.md` to see how a
   feature is described end to end.
2. `npm install`, `docker compose up -d db`, `npm run demo:reset`, `npm run dev` (README).
3. Run the gate before merging: `npm run lint && npm run typecheck && npm test && npm run build &&
   npm run test:e2e`. E2E resets the database it points at.
4. New behaviour starts with a spec under `specs/`, approved before planning; the Spec Kit
   commands are documented at https://github.com/github/spec-kit.
