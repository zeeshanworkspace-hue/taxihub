# Aurel Taxi — Next.js + Cloudflare starter

A premium taxi platform starter with a customer landing page, indicative fare calculator, booking request UI, driver portal, driver-services catalogue and editable fare settings.

## Included now

- Next.js App Router + TypeScript + Tailwind CSS
- Premium responsive landing page
- Fare calculator: default ₹20/km
- Driver platform fee setting: default ₹12/day
- GST percentage configurable (seed default is 18% for demonstration only; confirm tax applicability/rate with a tax professional)
- Admin pricing screen backed by Cloudflare D1 when deployed
- Fare estimate API
- D1 relational schema and initial migration
- Cloudflare OpenNext configuration for Workers, D1, R2 and KV

## Important production status

This is a working foundation / MVP scaffold, **not yet a live ride-hailing system**. Do not accept real rides or money until the following are implemented and tested:

1. Authentication, secure sessions and role-based access control. The admin settings PUT endpoint is intentionally marked TODO and must be protected before public deployment.
2. Booking persistence, driver dispatch, real route distance and live location tracking.
3. Razorpay (or another gateway) order creation, server-side signature/webhook verification, refunds and reconciliation.
4. Transaction-safe wallet ledger and withdrawal/payout workflow.
5. Document upload validation, private R2 access and driver verification.
6. Insurance/RTO operator workflows, provider agreements and applicable legal/tax review.
7. Rate limiting, monitoring, backups, privacy policy, terms and security testing.

## Requirements

- Node.js 20.19+ or a currently supported Node 22 release
- npm
- Cloudflare account for deployment

## Local setup

```bash
npm install
npm run dev
```

Open http://localhost:3000.

The UI uses default settings when Cloudflare bindings are not available.

## Cloudflare setup

1. Create a D1 database named `premium-taxi-db`.
2. Create an R2 bucket named `premium-taxi-uploads`.
3. Create a KV namespace.
4. Replace the placeholder D1 `database_id` and KV `id` in `wrangler.jsonc`.
5. Install dependencies and apply the migration:

```bash
npx wrangler d1 migrations apply premium-taxi-db --local
npx wrangler d1 migrations apply premium-taxi-db --remote
```

6. Generate Cloudflare types:

```bash
npm run cf-typegen
```

7. Build and preview:

```bash
npm run preview
```

8. Deploy:

```bash
npm run deploy
```

Set payment, map and authentication secrets using Cloudflare secrets, not source code:

```bash
npx wrangler secret put AUTH_SECRET
npx wrangler secret put RAZORPAY_KEY_ID
npx wrangler secret put RAZORPAY_KEY_SECRET
npx wrangler secret put RAZORPAY_WEBHOOK_SECRET
npx wrangler secret put MAPS_API_KEY
```

Check current OpenNext Cloudflare documentation before production deployment because framework adapter compatibility and configuration can change.

## Pricing

Default fare: ₹20/km. The fare calculator currently applies distance × per-km rate, plus configured base fare and minimum fare. Optional charges are stored as settings but are not yet applied to a booking quote.

Daily driver platform fee: ₹12 + configured GST. GST default is a demonstration setting only. Confirm the correct tax treatment and rate before collecting fees.

## Admin screen

Visit `/admin` to edit pricing. The API writes to D1 when deployed with bindings. **Do not expose this route to the public until authentication and Super Admin authorisation are implemented.**

## Mobile readiness

The app uses responsive Next.js pages and reusable API routes, which is a suitable base for a future PWA or Capacitor wrapper. A production PWA manifest, push notifications and native app packaging are still to be added.

## Suggested next milestones

- Milestone 1: Authentication and role-based access
- Milestone 2: Booking persistence, maps and driver dispatch
- Milestone 3: Razorpay payment + immutable wallet ledger
- Milestone 4: Driver onboarding and secure document storage
- Milestone 5: Admin operations, service applications, reports and notifications
- Milestone 6: PWA, testing, monitoring and launch hardening
