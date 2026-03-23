# Signal — Analytics & Event Tracking

**Last Updated:** March 2026  
**Tool:** Posthog (primary) + Vercel Analytics (web vitals)  
**NSM:** Weekly Active Users completing at least one AI action

---

## Table of Contents

1. [Setup & Initialization](#1-setup--initialization)
2. [User Identification](#2-user-identification)
3. [Event Reference](#3-event-reference)
4. [Key Funnels to Track](#4-key-funnels-to-track)
5. [Dashboards to Build](#5-dashboards-to-build)
6. [NSM Tracking](#6-nsm-tracking)
7. [Helper Functions](#7-helper-functions)

---

## 1. Setup & Initialization

```typescript
// lib/analytics.ts
import posthog from 'posthog-js';

export const analytics = {
  // Track an event
  track(event: string, properties?: Record<string, unknown>) {
    if (typeof window === 'undefined') return;
    posthog.capture(event, properties);
  },
  
  // Identify a user
  identify(userId: string, traits?: Record<string, unknown>) {
    if (typeof window === 'undefined') return;
    posthog.identify(userId, traits);
  },
  
  // Reset on logout
  reset() {
    if (typeof window === 'undefined') return;
    posthog.reset();
  },
  
  // Track page view manually
  page(path: string) {
    if (typeof window === 'undefined') return;
    posthog.capture('$pageview', { $current_url: path });
  },
};
```

---

## 2. User Identification

Call `identify` once after login/signup and whenever subscription changes.

```typescript
// After login or session restore
analytics.identify(user.id, {
  email: user.email,
  name: user.display_name,
  subscription_tier: user.subscription_tier,
  plan_type: subscription?.plan_type ?? null,
  created_at: user.created_at,
  referred_by: user.referred_by ? true : false,
});

// After upgrade
analytics.identify(user.id, {
  subscription_tier: 'pro',
  plan_type: 'monthly',
  upgraded_at: new Date().toISOString(),
});

// On logout
analytics.reset();
```

---

## 3. Event Reference

All events follow this naming convention: `noun_verb` (e.g. `draft_started`, `pick_drafted`).

### Auth Events

#### `user_signed_up`
```typescript
{
  method: 'email' | 'google',
  referral_code?: string,          // If signed up via referral
  has_referrer: boolean,
}
```

#### `user_logged_in`
```typescript
{
  method: 'email' | 'google',
}
```

#### `user_logged_out`
```typescript
// No properties needed
{}
```

---

### Onboarding Events

#### `onboarding_started`
```typescript
{
  is_guest: boolean,
}
```

#### `onboarding_step_completed`
```typescript
{
  step: 1 | 2 | 3 | 4,
  step_name: 'league_settings' | 'draft_position' | 'roster_slots' | 'tone_selection',
  scoring_format?: 'ppr' | 'half_ppr' | 'standard',  // Step 1
  league_size?: number,                               // Step 1
  draft_position?: number,                            // Step 2
  tone_selected?: string,                             // Step 4
}
```

#### `onboarding_completed`
```typescript
{
  scoring_format: string,
  league_size: number,
  draft_position: number,
  tone: string,
  time_to_complete_seconds: number,
}
```

---

### Draft Events

#### `draft_started`
```typescript
{
  session_id: string,
  scoring_format: string,
  league_size: number,
  draft_type: string,
  draft_position: number,
  tone: string,
  is_guest: boolean,
  is_pro: boolean,
}
```

**This fires an AI action for NSM tracking.**

#### `draft_pick_made`
```typescript
{
  session_id: string,
  round: number,
  pick: number,
  overall_pick: number,
  player_id: string,
  player_name: string,
  position: string,
  is_user_pick: boolean,
  ai_recommended: boolean,      // Was this the AI's top pick?
  ai_pick_rank?: number,        // 1, 2, or 3 — if it was recommended
  adp_tag: 'steal' | 'value' | 'reach' | null,
}
```

#### `ai_recommendation_requested`
```typescript
{
  session_id: string,
  round: number,
  pick: number,
  trigger: 'auto' | 'manual',  // Auto on user turn or manually clicked
  tone: string,
  is_pro: boolean,
}
```

**This fires an AI action for NSM tracking.**

#### `ai_recommendation_received`
```typescript
{
  session_id: string,
  round: number,
  latency_ms: number,
  picks_returned: number,    // 1 or 3
}
```

#### `draft_undo`
```typescript
{
  session_id: string,
  round: number,
  pick: number,
  undone_player_id: string,
  was_user_pick: boolean,
}
```

#### `draft_completed`
```typescript
{
  session_id: string,
  total_picks: number,
  user_picks: number,
  ai_acceptance_rate: number,   // % of turns where user took AI's top pick
  total_rounds: number,
  time_to_complete_minutes: number,
  is_pro: boolean,
}
```

#### `draft_abandoned`
```typescript
{
  session_id: string,
  round_reached: number,
  reason: 'user_closed' | 'paywall' | 'error',
}
```

#### `draft_round6_paywall_shown`
```typescript
{
  session_id: string,
  converted: false,  // Updated to true if they upgrade
}
```

---

### Grade Card Events

#### `grade_card_viewed`
```typescript
{
  session_id: string,
  grade: string,
  projected_pts: number,
  is_pro: boolean,
  viewed_full_breakdown: boolean,  // Pro only
}
```

**This fires an AI action for NSM tracking.**

#### `grade_card_shared`
```typescript
{
  session_id: string,
  grade: string,
  channel: 'download' | 'twitter' | 'copy_link',
  is_pro: boolean,
}
```

#### `grade_card_paywall_shown`
```typescript
{
  grade: string,
  trigger: 'grade_card',
}
```

---

### In-Season Events

#### `start_sit_analyzed`
```typescript
{
  league_id: string,
  week: number,
  players_analyzed: number,
  trigger: 'page_load' | 'refresh',
  is_pro: boolean,
}
```

**This fires an AI action for NSM tracking.**

#### `start_sit_recommendation_followed`
```typescript
{
  league_id: string,
  week: number,
  player_id: string,
  verdict: 'START' | 'SIT',
  // Only trackable with platform sync (Phase 3)
}
```

#### `trade_analyzed`
```typescript
{
  league_id: string,
  week: number,
  verdict: 'ACCEPT' | 'DECLINE' | 'COUNTER',
  giving_count: number,
  receiving_count: number,
  is_pro: boolean,
  free_uses_remaining_after: number,
}
```

**This fires an AI action for NSM tracking.**

#### `waiver_advice_viewed`
```typescript
{
  league_id: string,
  week: number,
  recommendations_count: number,
  is_pro: boolean,
}
```

**This fires an AI action for NSM tracking.**

#### `waiver_player_added`
```typescript
{
  league_id: string,
  week: number,
  player_id: string,
  player_rank: number,   // 1-5
}
```

#### `chat_message_sent`
```typescript
{
  thread_id: string,
  league_id: string,
  week: number,
  message_index: number,         // Position in thread (1 = first message)
  is_quick_prompt: boolean,      // Used a pre-seeded prompt
  response_latency_ms?: number,
}
```

**This fires an AI action for NSM tracking.**

#### `weekly_briefing_viewed`
```typescript
{
  league_id: string,
  week: number,
  action_items_count: number,
  is_pro: boolean,
}
```

**This fires an AI action for NSM tracking.**

---

### Paywall & Conversion Events

#### `paywall_shown`
```typescript
{
  trigger: string,                  // From PaywallTrigger type
  feature: string,                  // Human-readable feature name
  user_tier: 'free',
  current_page: string,
}
```

#### `upgrade_clicked`
```typescript
{
  trigger: string,                  // What paywall triggered this
  plan_selected: 'monthly' | 'season',
  price: 7.99 | 39.99,
}
```

#### `subscription_started`
```typescript
{
  plan_type: 'monthly' | 'season',
  amount: number,
  trigger: string,                  // What originally surfaced the paywall
  days_since_signup: number,
  total_ai_actions_before_upgrade: number,
  total_draft_sessions_before_upgrade: number,
}
```

#### `subscription_canceled`
```typescript
{
  plan_type: string,
  months_subscribed: number,
  cancel_reason?: string,           // If we add a cancel survey
}
```

#### `referral_link_copied`
```typescript
{
  source: 'grade_card' | 'settings' | 'dashboard',
}
```

#### `referral_signup_completed`
```typescript
{
  referral_code: string,
  referrer_id: string,
}
```

---

### Error Events

#### `ai_error`
```typescript
{
  feature: string,        // 'draft_pick' | 'grade_card' | 'chat' | etc.
  error_type: string,     // 'timeout' | 'api_error' | 'parse_error'
  error_message?: string,
  session_id?: string,
}
```

#### `sync_failed`
```typescript
{
  platform: string,
  error_type: string,
  league_id: string,
}
```

---

## 4. Key Funnels to Track

Build these in Posthog → Insights → Funnels:

### Funnel 1: New User → First AI Action
```
1. user_signed_up
2. onboarding_completed
3. draft_started
4. ai_recommendation_requested   ← First AI action
```
**Target:** > 70% complete all 4 steps

### Funnel 2: Draft → Grade Card → Upgrade
```
1. draft_completed
2. grade_card_viewed
3. grade_card_paywall_shown
4. upgrade_clicked
5. subscription_started
```
**Target:** > 3% reach step 5 from step 1

### Funnel 3: Free User Weekly Engagement
```
1. user_logged_in
2. Any AI action event
3. paywall_shown (if applicable)
4. upgrade_clicked (if paywall shown)
```

### Funnel 4: Guest → Account → Draft
```
1. onboarding_started (is_guest: true)
2. draft_started (is_guest: true)
3. grade_card_viewed (is_guest: true)
4. user_signed_up
```
**Target:** > 25% convert from guest draft to account

---

## 5. Dashboards to Build

### Dashboard 1: NSM Dashboard (check daily)
- WAU completing AI action (rolling 7-day)
- DAU completing AI action
- AI actions by type (pie chart)
- WAU trend (line chart, last 8 weeks)

### Dashboard 2: Revenue Dashboard (check weekly)
- MRR (line chart)
- New subscribers today / this week
- Churn rate
- Upgrade conversion rate (paywall shown → subscription started)
- Top upgrade triggers (bar chart)

### Dashboard 3: Draft Health (check during peak draft season)
- Drafts started today
- Draft completion rate
- AI acceptance rate (average)
- Round 6 paywall trigger rate
- Average draft session length

### Dashboard 4: Retention (check weekly)
- Week 1 / Week 2 / Week 4 retention
- Feature engagement by cohort
- Feature usage by free vs. Pro

---

## 6. NSM Tracking

**NSM definition:** A user is "active" in a week if they fire any of these events:
- `draft_started`
- `ai_recommendation_requested`
- `grade_card_viewed`
- `start_sit_analyzed`
- `trade_analyzed`
- `waiver_advice_viewed`
- `chat_message_sent`
- `weekly_briefing_viewed`

### NSM Calculation in Posthog
Create a custom metric:
```
Metric name: WAU AI Actions
Definition: Unique users who fired any [ai_action] event in the last 7 days
Denominator: Total registered users (non-guest)
```

### AI Action Wrapper
```typescript
// lib/analytics.ts — add this helper

const AI_ACTION_EVENTS = [
  'draft_started',
  'ai_recommendation_requested',
  'grade_card_viewed',
  'start_sit_analyzed',
  'trade_analyzed',
  'waiver_advice_viewed',
  'chat_message_sent',
  'weekly_briefing_viewed',
] as const;

export function trackAIAction(
  event: typeof AI_ACTION_EVENTS[number],
  properties?: Record<string, unknown>
) {
  analytics.track(event, {
    ...properties,
    is_ai_action: true,   // Easy filter in Posthog
  });
}
```

---

## 7. Helper Functions

### React Hook for analytics
```typescript
// hooks/useAnalytics.ts
import { useUser } from './useUser';
import { analytics } from '@/lib/analytics';

export function useAnalytics() {
  const { user } = useUser();
  
  function track(event: string, properties?: Record<string, unknown>) {
    analytics.track(event, {
      user_id: user?.id,
      subscription_tier: user?.subscription_tier,
      ...properties,
    });
  }
  
  return { track };
}
```

### Page View Tracking
```typescript
// app/layout.tsx or a dedicated provider
'use client';
import { usePathname, useSearchParams } from 'next/navigation';
import { useEffect } from 'react';
import { analytics } from '@/lib/analytics';

export function PageViewTracker() {
  const pathname = usePathname();
  const searchParams = useSearchParams();
  
  useEffect(() => {
    analytics.page(pathname + (searchParams.toString() ? '?' + searchParams : ''));
  }, [pathname, searchParams]);
  
  return null;
}
```

### Latency Measurement
```typescript
// Measure time from AI request to first token
export function measureAILatency(startTime: number): number {
  return Date.now() - startTime;
}

// Usage in draft pick API:
const startTime = Date.now();
// ... stream starts ...
analytics.track('ai_recommendation_received', {
  latency_ms: measureAILatency(startTime),
});
```
