# Signal — Environment & Infrastructure Setup

**Last Updated:** March 2026  
**Stack:** Next.js 14 + Supabase + Vercel + Stripe

Follow this guide in order on Day 1 before writing any feature code.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Environment Variables](#2-environment-variables)
3. [Supabase Setup](#3-supabase-setup)
4. [Stripe Setup](#4-stripe-setup)
5. [Vercel Setup](#5-vercel-setup)
6. [Local Development Setup](#6-local-development-setup)
7. [Third-Party Services](#7-third-party-services)
8. [Custom Domain Setup](#8-custom-domain-setup)
9. [Cron Jobs](#9-cron-jobs)
10. [Day 1 Checklist](#10-day-1-checklist)

---

## 1. Prerequisites

Install before starting:

```bash
# Node.js 20+
node --version  # Should be 20.x or higher

# Package manager
npm install -g pnpm  # Recommended over npm for Next.js

# Supabase CLI
npm install -g supabase

# Stripe CLI (for local webhook testing)
brew install stripe/stripe-cli/stripe  # macOS
# or: https://stripe.com/docs/stripe-cli#install

# Vercel CLI
npm install -g vercel
```

Required accounts (create before Day 1):
- [ ] [Supabase](https://supabase.com) — free tier is fine to start
- [ ] [Anthropic](https://console.anthropic.com) — need API key with claude-sonnet-4-5 access
- [ ] [Stripe](https://stripe.com) — start in test mode
- [ ] [Vercel](https://vercel.com) — free hobby plan is fine
- [ ] [Posthog](https://posthog.com) — free tier (1M events/mo)
- [ ] [Resend](https://resend.com) — free tier (3,000 emails/mo)
- [ ] [Sentry](https://sentry.io) — free tier

---

## 2. Environment Variables

### `.env.local` (local development — never commit)

```bash
# ── Supabase ──────────────────────────────────────────
NEXT_PUBLIC_SUPABASE_URL=https://[your-project].supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...  # Public anon key (safe to expose)
SUPABASE_SERVICE_ROLE_KEY=eyJ...       # SECRET — server only, never expose to client

# ── Anthropic ─────────────────────────────────────────
ANTHROPIC_API_KEY=sk-ant-...           # SECRET — server only

# ── Stripe ────────────────────────────────────────────
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...  # Test key to start
STRIPE_SECRET_KEY=sk_test_...                    # SECRET — server only
STRIPE_WEBHOOK_SECRET=whsec_...                  # From: stripe listen --print-secret

# Stripe Price IDs (from Stripe Dashboard)
STRIPE_PRICE_MONTHLY=price_...
STRIPE_PRICE_SEASON=price_...

# ── App ───────────────────────────────────────────────
NEXT_PUBLIC_APP_URL=http://localhost:3000       # Change in prod

# ── Analytics ─────────────────────────────────────────
NEXT_PUBLIC_POSTHOG_KEY=phc_...
NEXT_PUBLIC_POSTHOG_HOST=https://app.posthog.com

# ── Email ─────────────────────────────────────────────
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL=hello@signal.app

# ── Error Monitoring ──────────────────────────────────
NEXT_PUBLIC_SENTRY_DSN=https://...@sentry.io/...
SENTRY_ORG=signal
SENTRY_PROJECT=signal-web

# ── Cron ──────────────────────────────────────────────
CRON_SECRET=generate-a-random-string-here  # Used to authenticate cron calls
```

### Production Environment Variables
Set ALL of the above in Vercel Dashboard → Project → Settings → Environment Variables.

**Switch these for production:**
```bash
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...  # Live key
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...                  # New secret from live webhook
NEXT_PUBLIC_APP_URL=https://signal.app
```

### Variable Classification
| Prefix | Accessible in | Notes |
|---|---|---|
| `NEXT_PUBLIC_` | Browser + Server | Safe to expose — but don't put secrets here |
| (no prefix) | Server only | Never accessible in browser — for secrets |

---

## 3. Supabase Setup

### Step 1: Create Project
1. Go to [supabase.com/dashboard](https://supabase.com/dashboard)
2. New project → name: "signal" → choose region closest to your users (us-east-1)
3. Save the database password somewhere secure

### Step 2: Get Keys
Dashboard → Project Settings → API:
- Copy `Project URL` → `NEXT_PUBLIC_SUPABASE_URL`
- Copy `anon/public key` → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- Copy `service_role key` → `SUPABASE_SERVICE_ROLE_KEY`

### Step 3: Configure Auth

Dashboard → Authentication → Providers:
```
Email: ENABLE
  Confirm email: YES (recommended for production)
  Secure email change: YES

Google OAuth: ENABLE
  Client ID: [from Google Console]
  Client Secret: [from Google Console]
  Redirect URL: https://[project].supabase.co/auth/v1/callback
```

Dashboard → Authentication → URL Configuration:
```
Site URL: https://signal.app
Additional redirect URLs:
  https://signal.app/auth/callback
  http://localhost:3000/auth/callback
```

Dashboard → Authentication → Email Templates:
Customize the confirmation email to match Signal branding.

### Step 4: Apply Database Migrations

```bash
# Initialize Supabase locally
supabase init

# Link to your remote project
supabase link --project-ref [your-project-ref]

# Apply the migration from docs/
supabase db push

# Verify tables were created
supabase db diff  # Should show no diff if applied correctly

# Generate TypeScript types
supabase gen types typescript --linked > lib/supabase/types.ts
```

### Step 5: Apply Seed Data (local dev only)
```bash
# Reset DB + apply migrations + seed
supabase db reset

# This runs: migrations → seed.sql → generates fresh types
```

### Step 6: Configure Storage Buckets
Dashboard → Storage → New bucket:
```
Bucket name: grade-cards
Public: YES (grade card images should be publicly accessible via URL)
File size limit: 5MB
Allowed MIME types: image/png, image/jpeg
```

### Step 7: Set Up Edge Functions (optional — for cron)
```bash
# If using Supabase Edge Functions for cron jobs
supabase functions new reset-weekly-usage
```

---

## 4. Stripe Setup

### Step 1: Create Products
Follow `07-monetization-gating.md` → Section 1 exactly.

Save the Price IDs to your env vars:
```bash
STRIPE_PRICE_MONTHLY=price_1...
STRIPE_PRICE_SEASON=price_1...
```

### Step 2: Configure Customer Portal
Dashboard → Billing → Customer portal:
- Business information: Add Signal branding
- Allow plan changes: YES
- Allow cancellations: YES
- Show invoices: YES
- Save URL for reference: `https://billing.stripe.com/p/login/...`

### Step 3: Set Up Webhooks

**Local development:**
```bash
# In a separate terminal
stripe listen --forward-to localhost:3000/api/stripe/webhooks

# This prints your webhook secret:
# > Ready! Your webhook signing secret is whsec_xxx
# Copy to STRIPE_WEBHOOK_SECRET in .env.local
```

**Production:**
Dashboard → Developers → Webhooks → Add endpoint:
```
URL: https://signal.app/api/stripe/webhooks
Events to send:
  customer.subscription.created
  customer.subscription.updated
  customer.subscription.deleted
  invoice.payment_failed
  invoice.payment_succeeded
```
Copy the signing secret → `STRIPE_WEBHOOK_SECRET` in Vercel env vars.

### Step 4: Test Mode → Live Mode
- Build and test everything in test mode first
- Switch to live keys only when ready for real payments
- Live mode requires Stripe account activation (business details, bank account)

---

## 5. Vercel Setup

### Step 1: Create Project
```bash
# In project root
vercel

# Follow prompts:
# - Link to existing project or create new
# - Framework: Next.js
# - Root directory: ./
# - Build command: pnpm build (or npm run build)
# - Output: .next
```

### Step 2: Configure Environment Variables
Vercel Dashboard → Project → Settings → Environment Variables:
- Add ALL variables from Section 2
- Set scope: Production, Preview, Development (as appropriate)
- `NEXT_PUBLIC_*` variables: set on all environments
- Secret keys: Production only (or Production + Preview)

### Step 3: Configure Domains
Vercel Dashboard → Project → Domains:
```
Add: signal.app
Add: www.signal.app (redirect to signal.app)
```

### Step 4: Configure Functions
`vercel.json` in project root:
```json
{
  "functions": {
    "app/api/ai/**": {
      "maxDuration": 30
    },
    "app/api/stripe/webhooks": {
      "maxDuration": 10
    }
  },
  "crons": [
    {
      "path": "/api/cron/reset-usage",
      "schedule": "0 5 * * 2"
    },
    {
      "path": "/api/cron/generate-briefings",
      "schedule": "0 11 * * 2"
    }
  ]
}
```

### Step 5: Configure Headers
`next.config.ts`:
```typescript
const nextConfig = {
  async headers() {
    return [
      {
        source: '/api/:path*',
        headers: [
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'X-Frame-Options', value: 'DENY' },
        ],
      },
    ];
  },
};
```

---

## 6. Local Development Setup

### Initial Setup
```bash
# Clone repo
git clone [your-repo-url]
cd signal

# Install dependencies
pnpm install

# Copy env template
cp .env.example .env.local
# Fill in all values from Section 2

# Start local Supabase
supabase start
# This starts: DB on :54322, Studio on :54323, Auth on :54321

# Apply migrations + seed
supabase db reset

# Generate types
supabase gen types typescript --local > lib/supabase/types.ts

# Start dev server
pnpm dev
```

### Running With Stripe Webhooks Locally
```bash
# Terminal 1: Next.js
pnpm dev

# Terminal 2: Stripe webhook forwarding
stripe listen --forward-to localhost:3000/api/stripe/webhooks
```

### Supabase Studio
Access at `http://localhost:54323` — full Postgres GUI for local development.

### Useful Local Dev Commands
```bash
# View local DB logs
supabase logs

# Reset DB (wipes all data, re-runs migrations + seed)
supabase db reset

# Push local schema changes to remote
supabase db push

# Pull remote schema changes to local
supabase db pull

# Generate fresh TypeScript types
supabase gen types typescript --linked > lib/supabase/types.ts

# Open Supabase Studio for remote project
supabase studio
```

---

## 7. Third-Party Services

### Posthog
```typescript
// app/layout.tsx
import { PostHogProvider } from '@/components/providers/PosthogProvider';

// components/providers/PosthogProvider.tsx
'use client';
import posthog from 'posthog-js';
import { PostHogProvider } from 'posthog-js/react';
import { useEffect } from 'react';

export function PHProvider({ children }: { children: React.ReactNode }) {
  useEffect(() => {
    posthog.init(process.env.NEXT_PUBLIC_POSTHOG_KEY!, {
      api_host: process.env.NEXT_PUBLIC_POSTHOG_HOST,
      person_profiles: 'identified_only',
      capture_pageview: false,  // Manual pageview capture
    });
  }, []);
  
  return <PostHogProvider client={posthog}>{children}</PostHogProvider>;
}
```

### Sentry
```bash
# Install
pnpm add @sentry/nextjs

# Auto-configure
npx @sentry/wizard@latest -i nextjs
# This creates: sentry.client.config.ts, sentry.server.config.ts, instrumentation.ts
```

### Resend
```typescript
// lib/email.ts
import { Resend } from 'resend';
const resend = new Resend(process.env.RESEND_API_KEY);

export async function sendEmail({
  to,
  subject,
  html,
}: {
  to: string;
  subject: string;
  html: string;
}) {
  return resend.emails.send({
    from: process.env.RESEND_FROM_EMAIL!,
    to,
    subject,
    html,
  });
}
```

Verify your domain in Resend Dashboard → Domains → Add domain: `signal.app`
Add the DNS records Resend provides to your domain registrar.

---

## 8. Custom Domain Setup

### DNS Configuration (add to your registrar)
```
Type    Name     Value                           TTL
A       @        76.76.21.21                     Auto
CNAME   www      cname.vercel-dns.com           Auto

# Resend email authentication
TXT     @        v=spf1 include:amazonses.com ~all
CNAME   [x]._domainkey.signal.app  [from Resend]
TXT     _dmarc   v=DMARC1; p=none; rua=mailto:postmaster@signal.app
```

### SSL
Vercel handles SSL automatically once domain is connected.

---

## 9. Cron Jobs

### Weekly Usage Reset
```
Schedule:  Tuesday 5:00 AM UTC (12:00 AM ET)
Endpoint:  /api/cron/reset-usage
Auth:      Bearer CRON_SECRET header
Action:    Reset start_sit_count_this_week and trade_count_this_week for all users
```

### Weekly AI Briefings (Phase 2)
```
Schedule:  Tuesday 11:00 AM UTC (6:00 AM ET) — after reset
Endpoint:  /api/cron/generate-briefings
Auth:      Bearer CRON_SECRET header
Action:    Generate weekly briefing for all Pro users with active leagues
           Loops through users in batches of 10
           Rate limited: 1 Claude call per second to avoid API limits
```

### Player Data Refresh (Phase 2)
```
Schedule:  Every 6 hours
Endpoint:  /api/cron/refresh-players
Action:    Update player ADP, projections, injury status from data source
```

---

## 10. Day 1 Checklist

Complete in this order:

**Accounts & Services**
- [ ] Supabase project created, keys copied to .env.local
- [ ] Supabase: Auth configured (email + Google)
- [ ] Supabase: Database migrations applied
- [ ] Supabase: Seed data applied (local)
- [ ] Supabase: Storage bucket created (grade-cards)
- [ ] Anthropic: API key obtained, test call succeeds
- [ ] Stripe: Account created (test mode)
- [ ] Stripe: Products + prices created
- [ ] Stripe: Webhook endpoint configured
- [ ] Stripe: Local webhook listener running and secret copied
- [ ] Posthog: Project created, key copied
- [ ] Resend: Domain verified, API key copied
- [ ] Sentry: Project created, DSN copied

**Local Dev**
- [ ] `pnpm install` succeeds
- [ ] `.env.local` fully populated
- [ ] `pnpm dev` starts without errors
- [ ] Supabase Studio accessible at :54323
- [ ] `/api/health` returns 200 (create this endpoint)
- [ ] Test user created in Supabase Auth
- [ ] Test Stripe checkout completes (use test card 4242 4242 4242 4242)
- [ ] Test webhook updates subscription_tier in DB
- [ ] Test Claude API call returns valid response

**Vercel (deploy first version)**
- [ ] `vercel` linked and deployed
- [ ] All env vars added to Vercel Dashboard
- [ ] Preview deployment accessible
- [ ] Custom domain added
- [ ] SSL certificate active
- [ ] Production Stripe webhook configured pointing to signal.app
- [ ] Sentry receiving events from production

**Before First User**
- [ ] Google Analytics / Meta Pixel (if needed for ads)
- [ ] Privacy Policy page live
- [ ] Terms of Service page live
- [ ] Cookie notice (if EU users)
- [ ] Error monitoring tested end-to-end
- [ ] `pnpm build` succeeds locally
