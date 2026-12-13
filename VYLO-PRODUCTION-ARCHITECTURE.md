# VYLO — Recommended Production Architecture

**Status:** Recommended direction, not an implementation lock-in.  
**Product:** International, universal marketplace.  
**Goal:** Build a maintainable, fast, accessible marketplace that can grow into a serious web and mobile product.

## 1. Core decision

Do not constrain VYLO to a single HTML file. Use a proper application architecture with reusable components, routing, typed data, tests and a production build pipeline.

Recommended starting point:

| Layer | Recommendation | Why |
|---|---|---|
| Frontend | React + TypeScript + Vite | Mature ecosystem, fast development, reusable UI and straightforward deployment |
| Styling | Tailwind CSS + VYLO design tokens | Consistent responsive styling and design-system control |
| UI primitives | shadcn/ui + Radix UI primitives where appropriate | Accessible, customisable components whose source can live in the project |
| Icons | Lucide | Consistent, lightweight icon language |
| Motion | CSS first; Motion or Anime.js selectively | Keep everyday interactions fast; use richer animation only when justified |
| Routing | React Router | Clear route structure for marketplace, seller and account areas |
| Forms | React Hook Form + Zod | Reliable validation and typed form schemas |
| Server state | TanStack Query | Caching, loading, retries and synchronisation for backend data |
| Backend | Supabase | Authentication, Postgres database, row-level security and realtime features |
| Image delivery | Cloudinary or Supabase Storage behind an image-service abstraction | Optimisation, responsive image variants and flexible storage decisions |
| Hosting / edge | Cloudflare Pages or Workers, selected to match the final app architecture | CDN, deployment and edge capabilities |
| Testing | Playwright + Vitest + Testing Library | Browser journeys, unit tests and component behaviour |
| Monitoring | Sentry or equivalent, added when production needs justify it | Detect errors and diagnose real user issues |
| Analytics | Privacy-conscious product analytics, added with consent and regional compliance review | Understand usage without collecting unnecessary personal data |

This is a coherent default stack, not a requirement to use every package. Confirm current compatibility, pricing, security and licence before adoption.

## 2. Application structure

Organise by product domain rather than putting the whole app into a few giant files.

Suggested structure:

```text
vylo/
├── public/
├── src/
│   ├── app/
│   │   ├── router/
│   │   ├── providers/
│   │   └── layouts/
│   ├── components/
│   │   ├── ui/
│   │   └── shared/
│   ├── features/
│   │   ├── discovery/
│   │   ├── listings/
│   │   ├── search/
│   │   ├── messaging/
│   │   ├── profiles/
│   │   ├── seller/
│   │   ├── checkout/
│   │   └── moderation/
│   ├── lib/
│   │   ├── supabase/
│   │   ├── images/
│   │   ├── formatting/
│   │   └── validation/
│   ├── hooks/
│   ├── styles/
│   ├── types/
│   └── test/
├── supabase/
│   ├── migrations/
│   ├── functions/
│   └── seed/
├── e2e/
├── .env.example
├── package.json
└── vite.config.ts
```

Keep feature-specific UI, data access, validation and tests close to each feature. Shared components belong in `components/ui` only when they are genuinely reusable.

## 3. VYLO design system

- Use the approved VYLO colour tokens and Inter typography as the source of truth.
- Light mode is the initial product direction; do not introduce dark mode without a deliberate product decision.
- Use shadcn/ui as a starting point for accessible primitives, then customise them to VYLO. Never ship a default-looking shadcn clone.
- Build consistent product cards, image frames, listing galleries, price formatting, seller identity, badges, search, filters, dialogs, sheets, toasts and empty/error states.
- Design mobile and desktop as deliberate experiences, not one layout stretched across screen sizes.
- Use real product imagery and real data only. No invented reviews, sellers, sales figures or fake marketplace activity.
- Follow WCAG 2.2 AA as the target, including keyboard use, visible focus, contrast, labels, reduced motion and zoom support.

## 4. International marketplace foundations

International support must be built into the data model and UX from the beginning.

- Never hardcode one country, currency, phone format, address format, tax rule, payment provider or shipping provider.
- Store money as integer minor units plus an ISO currency code; format with locale-aware internationalisation APIs.
- Store timestamps in UTC and display them in the user's locale and timezone.
- Make country, region, locale, currency and measurement preferences explicit.
- Keep payment, payout, shipping, tax and identity-verification integrations behind provider interfaces.
- Enable checkout only in markets where the required payment, seller payout, shipping and compliance operations have been verified.
- Keep local classified transactions distinct from platform checkout. Do not imply VYLO guarantees or protects cash/off-platform meetups.
- Add country-specific availability and feature flags rather than pretending every feature works everywhere.

## 5. Security and trust

- Use Supabase Row Level Security for every user-owned or sensitive table; test policies with multiple user roles.
- Never expose service-role keys or private API secrets in browser code.
- Validate sensitive operations on the server or trusted edge functions, not only in the browser.
- Add rate limits, abuse reporting, blocking, moderation workflows and audit trails where appropriate.
- Treat uploads as untrusted: validate file type and size, process safely and avoid trusting client-provided metadata.
- Protect account, messaging, checkout and seller actions against IDOR and privilege escalation.
- Use environment variables and separate development, preview and production environments.
- Add backups, migration discipline and incident-recovery procedures before scaling.

## 6. Performance

- Lazy-load below-the-fold routes and heavy components.
- Optimise product images, generate responsive variants and use modern formats.
- Avoid loading 3D, animation or large UI libraries on ordinary listing pages.
- Paginate or infinitely load listings with stable cursors; do not fetch the entire marketplace at once.
- Use caching intentionally and invalidate stale marketplace data correctly.
- Set performance budgets and test on mid-range Android devices and slower networks.

## 7. Delivery phases

### Phase A — Foundations
- Approve architecture and repository structure.
- Set up React, TypeScript, Vite, Tailwind, routing, linting, formatting and tests.
- Implement design tokens, app shell, navigation and shared UI primitives.
- Configure environments, Supabase project, migrations and RLS baseline.

### Phase B — Marketplace MVP
- Browse and discover real listings.
- Search, sort and filter.
- Listing details, image gallery and seller profile.
- Authentication and account settings.
- Create, edit, pause and remove listings.
- Buyer-seller messaging, reporting and blocking.
- Clear empty, loading, error and success states.

### Phase C — Trust and transaction foundations
- Moderation and abuse handling.
- Market/country capability configuration.
- Checkout and seller payouts only after provider and compliance verification.
- Shipping/order tracking only where operationally supported.

### Phase D — Growth and optimisation
- Seller analytics and inventory tools.
- Saved searches, favourites and alerts.
- Performance optimisation, monitoring and product analytics.
- Optional AI listing assistance and richer visual experiences.

## 8. Rules for selecting libraries

1. Add a dependency only for a clear product or engineering need.
2. Check active maintenance, licence, security advisories, bundle size and compatibility.
3. Prefer accessible, well-documented primitives over copying entire templates.
4. Keep the design system owned by VYLO; do not let a library dictate the brand.
5. Avoid overlapping libraries that solve the same problem.
6. Do not introduce 3D or heavy animation into core shopping journeys without evidence it improves the experience.
7. Every important user journey must have automated tests.
8. Document architecture changes and update this file when decisions change.

## 9. Important migration note

The current single-file prototype is a reference and source of existing product behaviour, not the production architecture. Preserve and inspect its useful features, flows and visual decisions before migrating. Do not blindly discard working functionality or copy its entire implementation into the new app.

The production app should be built in a separate, clean project structure with a documented migration checklist. Keep the prototype available until the replacement has feature parity and has passed its tests.
