# Signal — Monetization & Gating Specification

**Last Updated:** March 2026  
**Payment Provider:** Stripe  
**Mobile IAP (Phase 4):** RevenueCat

---

## Table of Contents

1. [Stripe Product Setup](#1-stripe-product-setup)
2. [Entitlements Map](#2-entitlements-map)
3. [Usage Limit Tracking](#3-usage-limit-tracking)
4. [Paywall Triggers](#4-paywall-triggers)
5. [Upgrade Flow (Step by Step)](#5-upgrade-flow-step-by-step)
6. [Webhook Handler Logic](#6-webhook-handler-logic)
7. [Referral Program](#7-referral-program)
8. [Grace Period & Dunning](#8-grace-period--dunning)
9. [Revenue Tracking](#9-revenue-tracking)

---

## 1. Stripe Product Setup

Create these exactly in the Stripe Dashboard **before** writing any code.

### Products

#### Signal Pro — Monthly
```
Name:        Signal Pro
Description: Full access to all Signal AI features
Price ID:    price_pro_monthly  (save this to env)
Amount:      $7.99
Currency:    USD
Interval:    month
Metadata:
  tier:       pro
  plan_type:  monthly
```

#### Signal Pro — Season Pass
```
Name:        Signal Pro Season Pass
Description: Full 2026 NFL season — save $16 vs monthly
Price ID:    price_pro_season  (save this to env)
Amount:      $39.99
Currency:    USD
Interval:    year (or manual renewal — see note below)
Metadata:
  tier:       pro
  plan_type:  season
```

> **Note on Season Pass:** Consider using a Stripe "subscription with a fixed end date" or a one-time payment with manual renewal. The season ends ~February. Approach: create as monthly but cancel automatically after 7 billing cycles (July → January). Alternatively use a custom duration via subscription schedules.

### Customer Portal Configuration
Enable in Stripe Dashboard → Billing → Customer Portal:
- Allow subscription cancellation: YES
- Allow plan changes: YES (monthly ↔ season)
- Show invoice history: YES
- Allow payment method updates: YES

### Webhook Events to Handle
Register in Stripe Dashboard → Webhooks:
```
customer.subscription.created
customer.subscription.updated
customer.subscription.deleted
invoice.payment_failed
invoice.payment_succeeded
customer.subscription.trial_will_end  (if we add trials later)
```

Webhook endpoint: `https://signal.app/api/stripe/webhooks`

---

## 2. Entitlements Map

Full feature access matrix. Reference this when adding any feature gate.

| Feature | Free | Pro |
|---|---|---|
| **Draft** | | |
| Draft sessions per season | 1 | Unlimited |
| Rounds accessible | 1–5 | All |
| AI pick recommendations | Top 1 only | Top 3 + full reasoning |
| AI tone options | Conversational only | Punchy + Analyst + Conversational |
| Saved leagues | 1 | Up to 5 |
| **Post-Draft** | | |
| Grade card | Letter grade + verdict only | Full 5-section breakdown |
| Shareable grade card image | No | Yes |
| Waiver wire targets in grade | No | Yes |
| Position grades | No | Yes |
| **In-Season** | | |
| Start/Sit queries per week | 1 | Unlimited |
| Trade analyses per week | 2 | Unlimited |
| Waiver Wire Advisor | No | Yes |
| AI Chat | No | Yes |
| Weekly AI briefing card | Basic (read-only) | Full + notification |
| Platform API sync | No | Yes |
| **Notifications** | | |
| Injury alerts | Yes | Yes |
| Weekly briefing notification | No | Yes |
| Waiver deadline reminder | No | Yes |
| Trade received alert | No | Yes |

### Entitlements Check (TypeScript)

```typescript
// lib/entitlements.ts

export interface Entitlements {
  isPro: boolean;
  // Draft
  canStartDraft: boolean;
  maxDraftRounds: number;
  maxAIPicks: number;         // 1 or 3
  availableTones: Tone[];
  maxSavedLeagues: number;
  // Post-draft
  canSeeFullGradeCard: boolean;
  canShareGradeCard: boolean;
  // In-season
  startSitRemaining: number;  // -1 = unlimited
  tradeRemaining: number;     // -1 = unlimited
  canUseWaivers: boolean;
  canUseChat: boolean;
  canSyncRoster: boolean;
}

export function getEntitlements(
  user: User,
  usageCounts: UsageCounts
): Entitlements {
  const isPro = user.subscription_tier === 'pro';
  
  return {
    isPro,
    // Draft
    canStartDraft: isPro || usageCounts.draft_sessions_this_season < 1,
    maxDraftRounds: isPro ? 999 : 5,
    maxAIPicks: isPro ? 3 : 1,
    availableTones: isPro 
      ? ['punchy', 'analyst', 'conversational']
      : ['conversational'],
    maxSavedLeagues: isPro ? 5 : 1,
    // Post-draft
    canSeeFullGradeCard: isPro,
    canShareGradeCard: isPro,
    // In-season
    startSitRemaining: isPro ? -1 : Math.max(0, 1 - usageCounts.start_sit_count_this_week),
    tradeRemaining: isPro ? -1 : Math.max(0, 2 - usageCounts.trade_count_this_week),
    canUseWaivers: isPro,
    canUseChat: isPro,
    canSyncRoster: isPro,
  };
}
```

### Server-Side Gate (API routes)

```typescript
// lib/gates.ts
import { createServerClient } from '@/lib/supabase/server';
import { getEntitlements } from './entitlements';

export async function requirePro(): Promise<Response | null> {
  const supabase = createServerClient();
  const { data: { user } } = await supabase.auth.getUser();
  
  if (!user) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  const { data: userData } = await supabase
    .from('users')
    .select('subscription_tier')
    .eq('id', user.id)
    .single();
  
  if (userData?.subscription_tier !== 'pro') {
    return Response.json({ error: 'Pro required', code: 'UPGRADE_REQUIRED' }, { status: 403 });
  }
  
  return null; // No error, proceed
}

export async function checkAndIncrementUsage(
  userId: string,
  field: 'start_sit_count_this_week' | 'trade_count_this_week' | 'draft_sessions_this_season',
  limit: number
): Promise<{ allowed: boolean; remaining: number }> {
  const supabase = createServerClient();
  
  const { data } = await supabase
    .from('usage_counts')
    .select(field)
    .eq('user_id', userId)
    .single();
  
  const current = data?.[field] ?? 0;
  
  if (current >= limit) {
    return { allowed: false, remaining: 0 };
  }
  
  await supabase
    .from('usage_counts')
    .update({ [field]: current + 1, total_ai_actions: supabase.rpc('increment', { x: 1 }) })
    .eq('user_id', userId);
  
  return { allowed: true, remaining: limit - current - 1 };
}
```

---

## 3. Usage Limit Tracking

### What's Tracked

| Counter | Reset Frequency | Limit (Free) |
|---|---|---|
| `draft_sessions_this_season` | Never (manual reset end of season) | 1 |
| `start_sit_count_this_week` | Every Tuesday 12:00 AM UTC | 1 |
| `trade_count_this_week` | Every Tuesday 12:00 AM UTC | 2 |
| `total_ai_actions` | Never (lifetime counter) | N/A |

### Weekly Reset Cron Job
```typescript
// Supabase cron (pg_cron) — set up in Supabase Dashboard > Database > Extensions
// Or: Vercel cron via /api/cron/reset-usage

// Schedule: '0 5 * * 2' (Tuesday 5:00 AM UTC = Tuesday 12:00 AM ET)
// app/api/cron/reset-usage/route.ts
export async function GET(request: Request) {
  // Verify cron secret
  const authHeader = request.headers.get('authorization');
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  const supabase = createServiceRoleClient();
  
  const { error } = await supabase
    .from('usage_counts')
    .update({
      start_sit_count_this_week: 0,
      trade_count_this_week: 0,
      week_reset_at: new Date().toISOString(),
    });
  
  if (error) throw error;
  
  return Response.json({ success: true, reset_at: new Date().toISOString() });
}
```

### Draft Round Gate (Mid-Draft)
```typescript
// Checked in the draft board on every pick advance
// In draftStore.ts:

function advancePick() {
  const { currentRound, isPro } = get();
  
  if (!isPro && currentRound >= 5) {
    // Trigger upgrade modal, pause draft
    set({ showUpgradeModal: true, upgradeModalTrigger: 'draft-round-6' });
    return; // Don't advance
  }
  
  // Normal advance
  set({ currentRound: ..., currentPick: ... });
}
```

---

## 4. Paywall Triggers

Every paywall trigger maps to an `UpgradeModal` variant with specific copy.

### Trigger: `draft-round-6`
- **When:** Free user tries to draft in round 6+
- **Copy:** "Your draft isn't over — upgrade to continue"
- **Body:** "You've reached round 6. Pro members can draft all rounds."
- **CTA:** "Finish my draft ($7.99/mo)"
- **Dismissible:** YES — but offers "End draft here" as alt CTA

### Trigger: `grade-card`  
- **When:** Free user views grade card
- **Copy:** "See your full draft breakdown"
- **Body:** "You got [GRADE]. Pro members see strengths, weaknesses, waiver targets, and a shareable card."
- **CTA:** "See my full grade ($7.99/mo)"
- **Dismissible:** YES

### Trigger: `start-sit-limit`
- **When:** Free user has used 1 Start/Sit query this week
- **Copy:** "You've used your free Start/Sit for this week"
- **Body:** "Pro members get unlimited lineup analysis every week."
- **CTA:** "Upgrade to Pro"
- **Dismissible:** YES — shows "Come back next Tuesday"

### Trigger: `trade-limit`
- **When:** Free user has used 2 trade analyses this week
- **Copy:** "You've used your 2 free trade analyses"
- **CTA:** "Upgrade to Pro for unlimited"

### Trigger: `pro-feature`
- **When:** Free user clicks Waiver Wire, AI Chat, or Roster Sync
- **Copy:** "[Feature Name] is a Pro feature"
- **Body:** Feature-specific description
- **Shows blurred preview** of the feature behind the modal

### Trigger: `tone-limit`
- **When:** Free user tries to switch to Punchy or Analyst tone
- **Copy:** "More AI styles with Pro"
- **Body:** "The Conversational tone is free. Unlock Punchy and Analyst modes with Pro."

---

## 5. Upgrade Flow (Step by Step)

```
1. User hits paywall trigger
   → UpgradeModal opens
   → Both pricing options shown: $7.99/mo | $39.99/season (starred as "Best value")

2. User selects a plan and clicks CTA
   → POST /api/stripe/checkout
   Request body: {
     priceId: 'price_pro_monthly' or 'price_pro_season',
     successUrl: '/dashboard?upgraded=true',
     cancelUrl: '/pricing',
   }
   
3. API route:
   → Get authenticated user
   → Find or create Stripe customer (idempotent)
   → Create Stripe checkout session
   → Return { url: 'https://checkout.stripe.com/...' }

4. Client redirects to Stripe checkout URL
   → Stripe handles all payment UI
   → On success: redirects to /dashboard?upgraded=true

5. Stripe sends webhook: customer.subscription.created
   → Signal webhook handler fires
   → Update users.subscription_tier = 'pro'
   → Update subscriptions table
   → (Optional) Send welcome email via Resend

6. User lands on /dashboard?upgraded=true
   → Pro features unlocked
   → "Welcome to Pro!" success toast shown
   → URL param cleaned up

7. If checkout abandoned (user closes Stripe tab):
   → No webhook fires
   → User stays on free tier
   → Modal closed on return
```

---

## 6. Webhook Handler Logic

```typescript
// app/api/stripe/webhooks/route.ts

export async function POST(request: Request) {
  const body = await request.text();
  const signature = request.headers.get('stripe-signature')!;
  
  let event: Stripe.Event;
  
  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch {
    return Response.json({ error: 'Invalid signature' }, { status: 400 });
  }
  
  const supabase = createServiceRoleClient();
  
  switch (event.type) {
    
    case 'customer.subscription.created':
    case 'customer.subscription.updated': {
      const subscription = event.data.object as Stripe.Subscription;
      const customerId = subscription.customer as string;
      
      // Find user by Stripe customer ID
      const { data: user } = await supabase
        .from('users')
        .select('id')
        .eq('stripe_customer_id', customerId)
        .single();
      
      if (!user) break;
      
      const isActive = ['active', 'trialing'].includes(subscription.status);
      const tier = isActive ? 'pro' : 'free';
      const priceId = subscription.items.data[0]?.price.id;
      const planType = priceId === process.env.STRIPE_PRICE_SEASON ? 'season' : 'monthly';
      
      // Update user tier
      await supabase
        .from('users')
        .update({ subscription_tier: tier })
        .eq('id', user.id);
      
      // Upsert subscription record
      await supabase
        .from('subscriptions')
        .upsert({
          user_id: user.id,
          stripe_subscription_id: subscription.id,
          stripe_price_id: priceId,
          status: subscription.status,
          plan_type: planType,
          current_period_start: new Date(subscription.current_period_start * 1000).toISOString(),
          current_period_end: new Date(subscription.current_period_end * 1000).toISOString(),
          cancel_at_period_end: subscription.cancel_at_period_end,
        }, { onConflict: 'user_id' });
      
      break;
    }
    
    case 'customer.subscription.deleted': {
      const subscription = event.data.object as Stripe.Subscription;
      const customerId = subscription.customer as string;
      
      const { data: user } = await supabase
        .from('users')
        .select('id')
        .eq('stripe_customer_id', customerId)
        .single();
      
      if (!user) break;
      
      await supabase
        .from('users')
        .update({ subscription_tier: 'free' })
        .eq('id', user.id);
      
      await supabase
        .from('subscriptions')
        .update({ status: 'canceled' })
        .eq('user_id', user.id);
      
      // Send cancellation email
      await sendEmail({
        to: user.email,
        template: 'subscription_canceled',
        data: { name: user.display_name }
      });
      
      break;
    }
    
    case 'invoice.payment_failed': {
      const invoice = event.data.object as Stripe.Invoice;
      const customerId = invoice.customer as string;
      
      // Start grace period — don't immediately downgrade
      // Send payment failed email
      await sendEmail({
        to: getUserEmailByCustomerId(customerId),
        template: 'payment_failed',
        data: { updateUrl: await getCustomerPortalUrl(customerId) }
      });
      
      // Set grace period (handled by subscription.updated coming shortly)
      break;
    }
    
  }
  
  return Response.json({ received: true });
}
```

---

## 7. Referral Program

### How It Works
1. Every Pro user has a unique 8-character referral code (generated on signup, in `users.referral_code`)
2. Referral link: `https://signal.app/signup?ref=ABCD1234`
3. On signup with valid ref code: referred user gets **2 weeks Pro free** (no CC required)
4. When referred user completes their first Pro payment: referrer gets **1 month Pro free**

### Implementation

#### Signup with referral code
```typescript
// On signup: check for ?ref= in URL
// If valid code found:
// 1. Create referral record
// 2. Set trial on their Stripe subscription (14 days)
// 3. Store referred_by on user record

const referralCode = searchParams.get('ref');
if (referralCode) {
  const { data: referrer } = await supabase
    .from('users')
    .select('id')
    .eq('referral_code', referralCode)
    .single();
  
  if (referrer) {
    // Set referred_by on new user
    await supabase
      .from('users')
      .update({ referred_by: referrer.id })
      .eq('id', newUserId);
    
    // Create referral record
    await supabase
      .from('referrals')
      .insert({
        referrer_id: referrer.id,
        referred_id: newUserId,
        referral_code: referralCode,
        status: 'pending',
      });
    
    // Add 14-day trial to Stripe checkout
    checkoutParams.subscription_data = {
      trial_period_days: 14
    };
  }
}
```

#### Reward referrer on first payment
```typescript
// In webhook handler for invoice.payment_succeeded:
// Check if this user was referred and referral is 'pending'
// If yes: apply 1 month credit to referrer's Stripe subscription
// Update referral status to 'rewarded'

const { data: referral } = await supabase
  .from('referrals')
  .select('*')
  .eq('referred_id', userId)
  .eq('status', 'pending')
  .single();

if (referral) {
  // Add 1 month credit to referrer
  await stripe.subscriptions.update(referrerSubscriptionId, {
    trial_end: addMonths(currentPeriodEnd, 1).getTime() / 1000
  });
  
  await supabase
    .from('referrals')
    .update({ status: 'rewarded', reward_applied_at: new Date().toISOString() })
    .eq('id', referral.id);
  
  await sendEmail({
    to: referrerEmail,
    template: 'referral_reward',
    data: { months: 1, referredName: referredUser.display_name }
  });
}
```

---

## 8. Grace Period & Dunning

### Failed Payment Handling
```
Day 0:  invoice.payment_failed fires
         → Send "Payment failed" email with update link
         → DO NOT downgrade immediately
         → Show in-app banner: "Your payment failed — update your card"

Day 1:  Stripe auto-retries (configured in Stripe Dashboard → Billing → Retry schedule)
Day 3:  Stripe auto-retries again
Day 7:  Final retry. If still failed:
         → customer.subscription.deleted fires (or updated to status: canceled)
         → Downgrade to free tier
         → Send "Your Pro access has ended" email
```

### In-App Grace Period Banner
```typescript
// Show in AppNav when subscription.status === 'past_due'
// Banner: "Your payment failed. Update your card to keep Pro access."
// CTA: "Update payment" → Stripe customer portal
```

---

## 9. Revenue Tracking

### Key Metrics to Track in Posthog

```typescript
// On successful upgrade
posthog.capture('subscription_started', {
  plan_type: 'monthly' | 'season',
  amount: 7.99 | 39.99,
  trigger: 'draft-round-6' | 'grade-card' | ...,  // What triggered the upgrade
  days_since_signup: number,
  total_drafts_before_upgrade: number,
});

// On cancellation
posthog.capture('subscription_canceled', {
  plan_type: string,
  months_subscribed: number,
  last_active_week: number,
});

// On paywall shown (not necessarily converted)
posthog.capture('paywall_shown', {
  trigger: string,
  feature: string,
  converted: false,  // Updated to true on upgrade
});
```

### MRR Calculation
- Monthly Pro users: count × $7.99
- Season pass users: count × ($39.99 / 6 months avg NFL season) ≈ $6.67/mo equivalent
- Report both gross MRR and normalized MRR in analytics dashboard
