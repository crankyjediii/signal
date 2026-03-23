# Signal — Technical Specification

**Version:** 1.0  
**Last Updated:** March 2026  
**Stack:** Next.js 14 + Supabase + Claude API + Stripe + Vercel

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Tech Stack Details](#2-tech-stack-details)
3. [Project Structure](#3-project-structure)
4. [Authentication](#4-authentication)
5. [API Design](#5-api-design)
6. [Claude API Integration](#6-claude-api-integration)
7. [Stripe Integration](#7-stripe-integration)
8. [Data Flow](#8-data-flow)
9. [Performance Requirements](#9-performance-requirements)
10. [Security](#10-security)
11. [Error Handling](#11-error-handling)
12. [Testing Strategy](#12-testing-strategy)
13. [Deployment](#13-deployment)

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                    Client (Browser)                  │
│            Next.js 14 App Router + React             │
└───────────────────────┬─────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────┐
│                  Vercel Edge Network                  │
│              Next.js API Routes (Edge)                │
└──────────┬────────────┬──────────────────────────────┘
           │            │
┌──────────▼──┐  ┌──────▼──────────────────────────────┐
│  Supabase   │  │           Claude API                 │
│  Postgres   │  │      (Anthropic claude-sonnet-4-5)   │
│  Auth       │  └─────────────────────────────────────┘
│  Realtime   │
│  Storage    │
└─────────────┘
```

**Request flow:**
1. Client makes request to Next.js API route
2. API route authenticates via Supabase JWT
3. Checks entitlements (free vs Pro)
4. Calls Claude API with context
5. Streams response back to client
6. Logs event to Posthog

---

## 2. Tech Stack Details

### Frontend
- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript (strict mode)
- **Styling:** Tailwind CSS v3
- **State:** Zustand (client state) + React Query / SWR (server state)
- **Forms:** React Hook Form + Zod validation
- **Charts:** Recharts
- **Canvas:** html2canvas (grade card image generation)
- **Animations:** Framer Motion (minimal, performance-conscious)

### Backend
- **Runtime:** Vercel Edge Functions (API routes)
- **Database:** Supabase (Postgres 15)
- **Auth:** Supabase Auth (email/password + Google OAuth)
- **Realtime:** Supabase Realtime (draft board live updates, Phase 3)
- **File Storage:** Supabase Storage (grade card images)
- **ORM:** Supabase JS client (typed with generated types)

### External Services
- **AI:** Anthropic Claude API (claude-sonnet-4-5)
- **Payments:** Stripe (subscriptions + webhooks)
- **Analytics:** Posthog (events + session replay)
- **Email:** Resend (transactional)
- **Error Monitoring:** Sentry
- **Push Notifications:** Web Push API (service worker)

### Mobile (Phase 4)
- **Framework:** React Native + Expo (SDK 51+)
- **Navigation:** Expo Router
- **IAP:** RevenueCat
- **Push:** Expo Notifications

---

## 3. Project Structure

```
signal/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Auth group (no nav)
│   │   ├── login/
│   │   ├── signup/
│   │   └── callback/             # OAuth callback
│   ├── (app)/                    # Main app (requires auth)
│   │   ├── dashboard/
│   │   ├── draft/
│   │   │   └── [sessionId]/
│   │   ├── grade/
│   │   │   └── [sessionId]/
│   │   ├── chat/
│   │   ├── tools/
│   │   │   ├── start-sit/
│   │   │   ├── trade/
│   │   │   └── waivers/
│   │   └── settings/
│   ├── (marketing)/              # Public pages
│   │   ├── page.tsx              # Landing
│   │   ├── pricing/
│   │   └── about/
│   └── api/                      # API routes
│       ├── ai/
│       │   ├── draft-pick/
│       │   ├── grade-card/
│       │   ├── start-sit/
│       │   ├── trade/
│       │   ├── waivers/
│       │   └── chat/
│       ├── stripe/
│       │   ├── checkout/
│       │   ├── portal/
│       │   └── webhooks/
│       └── user/
│           ├── leagues/
│           └── profile/
├── components/
│   ├── ui/                       # Primitive components
│   │   ├── Button.tsx
│   │   ├── Badge.tsx
│   │   ├── Card.tsx
│   │   └── ...
│   ├── draft/                    # Draft-specific components
│   │   ├── DraftBoard.tsx
│   │   ├── PlayerList.tsx
│   │   ├── AIPanel.tsx
│   │   ├── RosterTracker.tsx
│   │   └── ...
│   ├── grade/
│   ├── dashboard/
│   ├── chat/
│   └── tools/
├── lib/
│   ├── supabase/
│   │   ├── client.ts             # Browser client
│   │   ├── server.ts             # Server client
│   │   └── types.ts              # Generated DB types
│   ├── claude/
│   │   ├── client.ts
│   │   └── prompts/              # All system prompts
│   ├── stripe/
│   │   ├── client.ts
│   │   └── products.ts
│   ├── utils/
│   └── constants.ts
├── hooks/
│   ├── useUser.ts
│   ├── useDraft.ts
│   ├── useEntitlements.ts
│   └── ...
├── stores/
│   ├── draftStore.ts
│   └── userStore.ts
├── types/
│   └── index.ts
├── docs/                         # ← You are here
├── supabase/
│   ├── migrations/
│   └── seed.sql
└── public/
```

---

## 4. Authentication

### Strategy
Supabase Auth with email/password and Google OAuth.

### Session Management
- JWTs stored in HTTP-only cookies (Supabase SSR helper)
- Server components read session via `createServerClient`
- Client components use `createBrowserClient`
- Middleware refreshes tokens on every request

### Middleware (middleware.ts)
```typescript
// Runs on every request
// 1. Refresh Supabase session
// 2. Redirect unauthenticated users from (app) routes to /login
// 3. Pass user through to route handlers
```

### Auth Flows
- **Email signup:** Email + password → email confirmation → dashboard
- **Google OAuth:** OAuth flow → callback → upsert profile → dashboard
- **Guest mode:** No auth, localStorage draft state, conversion prompt post-draft
- **Password reset:** Email link → reset page → redirect to login

### Row Level Security
All DB tables have RLS enabled. See `03-database-schema.md` for policies.

---

## 5. API Design

All API routes are under `/api/`. Routes follow REST conventions where possible, streaming endpoints are SSE.

### Auth
All `/api/ai/*` and `/api/user/*` routes require a valid Supabase session. Unauthenticated requests return `401`.

### Rate Limiting
Applied at Vercel Edge level:
- Free users: 20 AI requests/day
- Pro users: 200 AI requests/day
- Draft recommendations: exempt from limit during active draft session

### Endpoints

#### `POST /api/ai/draft-pick`
Streaming SSE endpoint.

Request:
```json
{
  "leagueId": "uuid",
  "draftSessionId": "uuid",
  "round": 3,
  "pick": 7,
  "availablePlayers": ["player_ids"],
  "draftedPlayers": ["player_ids"],
  "myRoster": ["player_ids"],
  "tone": "analyst"
}
```

Response: SSE stream of JSON chunks
```
data: {"type": "pick", "index": 0, "player": {...}, "reasoning": "...", "tag": "steal"}
data: {"type": "pick", "index": 1, ...}
data: {"type": "done"}
```

#### `POST /api/ai/grade-card`
Request:
```json
{
  "draftSessionId": "uuid",
  "roster": ["player_ids"],
  "leagueContext": {...}
}
```

Response:
```json
{
  "grade": "A+",
  "verdict": "Elite team...",
  "projectedPts": 142.4,
  "strengths": ["...", "..."],
  "weaknesses": ["..."],
  "waiverTargets": [{...}, {...}, {...}]
}
```

#### `POST /api/ai/start-sit`
```json
{
  "leagueId": "uuid",
  "players": ["player_ids"],
  "week": 7
}
```

#### `POST /api/ai/trade`
```json
{
  "leagueId": "uuid",
  "giving": ["player_ids"],
  "receiving": ["player_ids"]
}
```

#### `POST /api/ai/waivers`
```json
{
  "leagueId": "uuid",
  "week": 7,
  "availablePlayers": ["player_ids"]
}
```

#### `POST /api/ai/chat`
Streaming SSE endpoint.
```json
{
  "leagueId": "uuid",
  "week": 7,
  "messages": [{"role": "user", "content": "..."}],
  "threadId": "uuid"
}
```

#### `POST /api/stripe/checkout`
Creates Stripe checkout session.
```json
{
  "priceId": "price_xxx",
  "successUrl": "/dashboard?upgraded=true",
  "cancelUrl": "/pricing"
}
```

#### `POST /api/stripe/webhooks`
Handles Stripe events:
- `customer.subscription.created` → update user.subscription_tier
- `customer.subscription.updated` → update tier
- `customer.subscription.deleted` → downgrade to free
- `invoice.payment_failed` → send email, start grace period

---

## 6. Claude API Integration

### Client Setup
```typescript
// lib/claude/client.ts
import Anthropic from '@anthropic-ai/sdk';

export const claude = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

export const CLAUDE_MODEL = 'claude-sonnet-4-5';
export const MAX_TOKENS = 1024;
```

### Streaming Pattern
```typescript
// In API route
const stream = claude.messages.stream({
  model: CLAUDE_MODEL,
  max_tokens: MAX_TOKENS,
  system: systemPrompt,
  messages: [{ role: 'user', content: userMessage }],
});

// Convert to Web ReadableStream for SSE
const readable = new ReadableStream({
  async start(controller) {
    for await (const chunk of stream) {
      if (chunk.type === 'content_block_delta') {
        controller.enqueue(
          new TextEncoder().encode(
            `data: ${JSON.stringify({ text: chunk.delta.text })}\n\n`
          )
        );
      }
    }
    controller.enqueue(new TextEncoder().encode('data: [DONE]\n\n'));
    controller.close();
  },
});

return new Response(readable, {
  headers: {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    Connection: 'keep-alive',
  },
});
```

### Context Injection Pattern
Every AI call injects the full user context. See `04-prompt-library.md` for all prompts.

### Token Budget by Feature
| Feature | Max Input Tokens | Max Output Tokens |
|---|---|---|
| Draft pick | ~800 | 512 |
| Grade card | ~600 | 768 |
| Start/Sit (full) | ~1200 | 1024 |
| Trade analyzer | ~500 | 512 |
| Waiver wire | ~1000 | 768 |
| Chat message | ~2000 | 1024 |

### Error Handling
```typescript
try {
  const response = await claude.messages.create({...});
} catch (error) {
  if (error instanceof Anthropic.APIError) {
    if (error.status === 529) {
      // Overloaded — retry with exponential backoff
    }
    if (error.status === 400) {
      // Bad request — log and return graceful error
    }
  }
}
```

---

## 7. Stripe Integration

### Products to Create in Stripe Dashboard
```
Product: Signal Pro Monthly
  Price ID: price_pro_monthly
  Amount: $7.99
  Interval: month
  Metadata: { tier: "pro" }

Product: Signal Pro Season
  Price ID: price_pro_season
  Amount: $39.99
  Interval: year (or one-time with custom period)
  Metadata: { tier: "pro" }
```

### Customer Flow
1. User clicks "Upgrade" → POST /api/stripe/checkout
2. Redirect to Stripe hosted checkout
3. On success → redirect to /dashboard?upgraded=true
4. Stripe webhook fires `customer.subscription.created`
5. Webhook handler updates `users.subscription_tier = 'pro'`
6. User sees Pro features immediately

### Entitlements Check Pattern
```typescript
// hooks/useEntitlements.ts
export function useEntitlements() {
  const { user } = useUser();
  
  return {
    isPro: user?.subscription_tier === 'pro',
    canDraft: user?.draft_sessions_this_season < 1 || user?.subscription_tier === 'pro',
    canSeeFullGrade: user?.subscription_tier === 'pro',
    startSitRemaining: user?.subscription_tier === 'pro' ? Infinity : 
      Math.max(0, 1 - (user?.start_sit_count_this_week ?? 0)),
    tradeRemaining: user?.subscription_tier === 'pro' ? Infinity :
      Math.max(0, 2 - (user?.trade_count_this_week ?? 0)),
  };
}
```

### Webhook Security
```typescript
// Verify Stripe webhook signature
const event = stripe.webhooks.constructEvent(
  body,
  signature,
  process.env.STRIPE_WEBHOOK_SECRET
);
```

---

## 8. Data Flow

### Draft Flow
```
User opens /draft/[sessionId]
  → Load draft session from DB (or create new)
  → Load league config
  → Load player pool (ADP-sorted)
  → Render DraftBoard

User's turn detected
  → Auto-trigger AI recommendation
  → POST /api/ai/draft-pick
  → Claude streams response
  → Render AIPanel with streaming picks

User clicks "Draft [Player]"
  → Update draftSession.picks[] in DB
  → Mark player as drafted in UI
  → Advance pick counter
  → Trigger next AI recommendation if still user's turn

User clicks "Other pick"
  → Mark player as drafted (not user's pick)
  → Advance counter

Draft ends (all roster slots filled)
  → POST /api/ai/grade-card
  → Save grade to DB
  → Redirect to /grade/[sessionId]
```

### Weekly Dashboard Flow (Phase 2)
```
User opens /dashboard
  → Check last_sync timestamp
  → If > 1 hour old: trigger background sync
  → Load dashboard data from DB (cached)
  → Render with loading states for AI briefing

AI Briefing (generated Tuesday morning via cron)
  → Cron job: POST /api/ai/briefing for each active Pro user
  → Save briefing to DB
  → Push notification sent
  → Rendered from cache on dashboard load
```

---

## 9. Performance Requirements

| Metric | Target | How |
|---|---|---|
| Draft pick first byte | < 800ms | Edge function, cached player data |
| Draft pick complete | < 3s | Streaming (user sees first token in ~800ms) |
| Dashboard load | < 1.5s | SSR + cached data |
| Grade card generation | < 4s | Claude call + html2canvas |
| Chat first byte | < 1s | Streaming |
| Page transitions | < 300ms | Next.js prefetching |

### Caching Strategy
- Player pool data: ISR (revalidate every 6 hours)
- User roster: SWR with 5-minute cache
- AI briefing cards: stored in DB, no re-generation on load
- Grade cards: generated once, stored in Supabase Storage

---

## 10. Security

### Environment Variables (never commit)
See `08-infra-setup.md` for full list.

### Input Sanitization
- All user input validated with Zod before DB write
- Player IDs validated against known player pool
- AI prompts never include raw user input — only structured data

### API Security
- All routes require auth (Supabase JWT verification)
- Rate limiting per user at edge
- Stripe webhook signature verified on every call
- CORS: only allow from signal.app domain

### Data Privacy
- No PII stored beyond email and display name
- Roster data never shared between users
- Grade cards with user data only accessible by owner
- Public leaderboard is opt-in only

### Supabase RLS
All tables have row-level security. Users can only read/write their own data. See `03-database-schema.md`.

---

## 11. Error Handling

### Client-Side
```typescript
// Global error boundary in layout.tsx
// Per-feature error boundaries in each major section
// Toast notifications for non-fatal errors
// Full error page for fatal errors
```

### API Errors
| Status | Meaning | Client behavior |
|---|---|---|
| 401 | Unauthenticated | Redirect to /login |
| 403 | Forbidden (paywall) | Show upgrade modal |
| 429 | Rate limited | Show "too many requests" toast |
| 500 | Server error | Show "something went wrong" + Sentry capture |
| 529 | Claude overloaded | Retry with backoff, show "AI busy" if exhausted |

### Claude Failures
- Timeout after 30s
- If Claude returns malformed JSON: fall back to plain text parsing
- If Claude call fails completely: show graceful error ("AI unavailable, try again")
- Never crash the draft because AI failed — AI is an enhancement, not a blocker

---

## 12. Testing Strategy

### Unit Tests (Jest + React Testing Library)
- All utility functions in `lib/`
- Entitlements logic
- Prompt construction functions
- Zod schema validation

### Integration Tests
- API route handlers (mock Supabase + Claude)
- Stripe webhook handler
- Auth flow

### E2E Tests (Playwright)
- Complete draft flow (guest + authenticated)
- Upgrade flow
- Start/Sit, Trade, Waiver flows
- Grade card generation

### Manual QA Checklist
- [ ] Draft completes without errors (free user, 5 rounds)
- [ ] Draft paywalls at round 6 for free user
- [ ] Grade card generates correctly
- [ ] Grade card shareable image downloads
- [ ] Stripe checkout completes
- [ ] Webhook updates subscription tier
- [ ] Pro features unlock immediately after payment

---

## 13. Deployment

### Environments
- **Local:** `localhost:3000` + local Supabase
- **Preview:** Auto-deployed on every PR (Vercel previews)
- **Production:** `signal.app` — deploys from `main` branch

### Vercel Config
```json
{
  "buildCommand": "next build",
  "outputDirectory": ".next",
  "framework": "nextjs",
  "regions": ["iad1"],
  "functions": {
    "app/api/ai/**": {
      "maxDuration": 30
    }
  }
}
```

### Environment Variables
Set in Vercel dashboard (not in `.env.production`). See `08-infra-setup.md`.

### Database Migrations
```bash
# Apply migration
supabase db push

# Generate types after schema change
supabase gen types typescript --linked > lib/supabase/types.ts
```

### Monitoring
- Sentry: error tracking + performance
- Vercel Analytics: web vitals
- Posthog: product analytics
- Supabase Dashboard: DB health, query performance
- Stripe Dashboard: revenue, failed payments
