# Signal — Launch Checklist

**Last Updated:** March 2026

Three launch gates:
1. **Soft Launch** — share with 10 test users, find real bugs
2. **Pre-Season Launch** — public, before NFL draft season (July)
3. **In-Season Launch** — full feature set live (September, Week 1)

---

## Table of Contents

1. [Soft Launch Checklist](#1-soft-launch-checklist)
2. [Pre-Season Launch Checklist](#2-pre-season-launch-checklist)
3. [In-Season Launch Checklist](#3-in-season-launch-checklist)
4. [Post-Launch Monitoring](#4-post-launch-monitoring)
5. [Rollback Plan](#5-rollback-plan)

---

## 1. Soft Launch Checklist

**Goal:** 10 real users complete a full draft. Find crashes before public launch.

### Core Functionality
- [ ] Guest draft flow completes end-to-end without errors
- [ ] Authenticated draft flow completes end-to-end
- [ ] AI recommendations return in < 3 seconds (test 5x)
- [ ] AI responses are valid JSON (test all 3 tones)
- [ ] Mark as drafted works and syncs correctly
- [ ] Undo works correctly
- [ ] Round counter advances correctly for snake draft
- [ ] Draft session saves to DB on every pick
- [ ] Resuming a mid-draft session works
- [ ] Grade card generates correctly post-draft
- [ ] Grade card shows letter-only for free users
- [ ] Grade card shows full breakdown for Pro users
- [ ] html2canvas grade card download works in Chrome + Safari + Firefox

### Auth
- [ ] Email signup + confirmation flow works
- [ ] Google OAuth flow works
- [ ] Password reset flow works
- [ ] Session persists across browser restarts
- [ ] Logout clears session
- [ ] Guest state merges correctly on signup

### Payments
- [ ] Stripe test checkout completes (card: 4242 4242 4242 4242)
- [ ] Webhook updates `subscription_tier = 'pro'` in DB
- [ ] Pro features unlock immediately after payment
- [ ] Stripe customer portal accessible from settings
- [ ] Failed payment handled gracefully (use test card 4000 0000 0000 0341)
- [ ] Subscription cancellation downgrades tier

### Free vs Pro Gating
- [ ] Free user: draft pauses at round 6 with upgrade modal
- [ ] Free user: grade card shows letter only + paywall
- [ ] Free user: Start/Sit limited to 1/week
- [ ] Free user: Trade limited to 2/week
- [ ] Free user: Waiver Wire shows paywall
- [ ] Free user: AI Chat shows paywall
- [ ] Free user: tone locked to Conversational
- [ ] Pro user: all features accessible
- [ ] Usage counts increment correctly
- [ ] Weekly usage reset runs correctly (test manually)

### Error States
- [ ] Claude API timeout shows graceful error
- [ ] Draft continues if AI fails (not blocked)
- [ ] Network offline shows helpful message
- [ ] Invalid draft session ID shows 404
- [ ] Rate limit hit shows appropriate message
- [ ] Sentry capturing errors in production

### Performance
- [ ] Dashboard loads in < 1.5s (Lighthouse)
- [ ] Draft board renders 20 players without jank
- [ ] No memory leaks during long draft sessions
- [ ] Mobile: all core flows work on iPhone Safari

---

## 2. Pre-Season Launch Checklist

**Goal:** Public launch. Ready for anyone to sign up and use.

### All Soft Launch items above ✓ PLUS:

### Landing Page
- [ ] Landing page live at signal.app
- [ ] Hero copy and CTA are clear and convert
- [ ] "Try the draft now" CTA works
- [ ] Pricing page live and accurate
- [ ] FAQ covers: "What leagues does this work with?" "Is my data private?" "What happens to my data?"
- [ ] Mobile responsive (test on real devices)
- [ ] Page load < 2s (Lighthouse performance > 90)
- [ ] OG image set for social sharing

### Legal & Compliance
- [ ] Privacy Policy live at /privacy
- [ ] Terms of Service live at /terms
- [ ] Cookie banner shown on first visit (if applicable for EU users)
- [ ] Data deletion flow works (Settings → Delete Account)
- [ ] GDPR-compliant analytics (Posthog configured for cookie-less if needed)

### Email
- [ ] Signup confirmation email sends and looks correct
- [ ] Upgrade confirmation email sends
- [ ] Failed payment email sends
- [ ] Cancellation email sends
- [ ] Resend domain verified (DKIM/SPF passing)
- [ ] Emails render correctly in Gmail + Apple Mail + Outlook

### SEO & Discovery
- [ ] `<title>` and `<meta description>` set on all public pages
- [ ] `robots.txt` allows indexing
- [ ] `sitemap.xml` generated
- [ ] Google Search Console: site submitted
- [ ] OG tags correct for landing page, pricing, and grade card shares

### Security
- [ ] All API routes require authentication
- [ ] Stripe webhook signature verified
- [ ] No API keys in client-side code
- [ ] Rate limiting active on AI endpoints
- [ ] Security headers set (X-Content-Type-Options, X-Frame-Options)
- [ ] Supabase RLS tested with a second test account
- [ ] No SQL injection vulnerabilities (Supabase parameterized queries)

### Monitoring
- [ ] Sentry: production DSN configured
- [ ] Sentry: source maps uploaded for readable stack traces
- [ ] Posthog: events flowing in production
- [ ] Vercel Analytics: web vitals tracking
- [ ] Stripe Dashboard: test mode disabled, live mode active
- [ ] Uptime monitor set up (UptimeRobot or Better Uptime, free tier)
- [ ] Alert configured: if error rate > 5% in 5 minutes → notify

### Referral System
- [ ] Referral codes generated for all users
- [ ] Referral link works (signup with ?ref=CODE)
- [ ] Referred user gets 14-day trial on signup
- [ ] Referrer gets 1 month credit when referred user pays
- [ ] Share buttons on grade card include referral link

### Go-Live Steps (in order)
```
1. Switch Stripe from test mode to live mode
2. Update STRIPE_SECRET_KEY in Vercel to live key
3. Update NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY to live key
4. Create new Stripe webhook in live mode, update STRIPE_WEBHOOK_SECRET
5. Deploy to production
6. Test real payment with $1 test (then refund)
7. Announce
```

---

## 3. In-Season Launch Checklist

**Goal:** Full in-season feature suite live. Week 1 of NFL season.

### All Pre-Season items ✓ PLUS:

### In-Season Features
- [ ] Weekly Dashboard renders correctly with real roster data
- [ ] AI Briefing Card generates and displays (Tuesday morning)
- [ ] Start/Sit Advisor works with current week context
- [ ] Trade Analyzer works correctly
- [ ] Waiver Wire Advisor works (Pro only)
- [ ] AI Chat thread creation + persistence works
- [ ] Chat history loads on return visit
- [ ] Chat context includes full roster + matchup

### Platform Integrations (Phase 3 — if ready)
- [ ] Sleeper: OAuth flow works
- [ ] Sleeper: Roster syncs correctly
- [ ] Sleeper: Injuries/statuses update correctly
- [ ] Sync failure handled gracefully (fallback to manual)
- [ ] "Last synced X minutes ago" indicator accurate

### Notifications (Phase 2)
- [ ] Web push permission prompt appears
- [ ] Injury alert fires within 30 minutes of player status change
- [ ] Tuesday briefing notification fires at correct time
- [ ] Waiver deadline notification fires Wednesday evening
- [ ] User can opt out of individual notification types

### Performance Under Load
- [ ] Load test: 100 concurrent draft sessions
- [ ] Claude API: monitor cost per user over first week
- [ ] DB: query performance with real data (no N+1 queries)
- [ ] Caching: briefings not re-generated on every page load
- [ ] CDN: static assets served via Vercel edge

### Data
- [ ] Player pool is current for the 2026 season
- [ ] ADP data updated (from FantasyPros or Sleeper ADP)
- [ ] Projections updated
- [ ] Bye weeks accurate for the season
- [ ] Injury statuses pulling from reliable source

### Support
- [ ] Contact email set up: support@signal.app
- [ ] Response to first user support emails within 24h
- [ ] Common issues documented in FAQ

---

## 4. Post-Launch Monitoring

### Daily (during draft season)
- [ ] Check Sentry for new errors — resolve any P0 within 2 hours
- [ ] Check Posthog NSM: WAU AI actions trending correctly
- [ ] Check Vercel: function error rate < 1%
- [ ] Check Supabase: no slow queries (> 500ms)
- [ ] Check Stripe: no failed payments spiking
- [ ] Check Claude API costs: alert if > $0.15/user/day average

### Weekly
- [ ] Review upgrade conversion rate vs. target (> 3%)
- [ ] Review AI acceptance rate vs. target (> 60%)
- [ ] Review grade card share rate (> 15% of Pro users)
- [ ] Review churn rate (target < 8%/mo)
- [ ] Update player data if needed

### Weekly Cron Job Health
- [ ] Confirm weekly usage reset ran (Tuesday 5 AM UTC)
- [ ] Confirm weekly briefings generated (Tuesday 11 AM UTC)
- [ ] Check cron logs for errors

### Cost Monitoring
Track weekly:
```
Claude API spend: $ per week
Supabase: requests per week
Vercel: function invocations per week  
Stripe: fees per week
Total infra cost per paying user: should be < $1.50/mo
```

**Alerts to configure:**
- Claude API: > $50/day → Slack alert
- Supabase: approaching plan limit → email alert
- Error rate: > 5% in 5 minutes → PagerDuty/email

---

## 5. Rollback Plan

### If a deployment breaks production:

**Immediate (< 5 minutes):**
```bash
# Revert to previous deployment in Vercel
# Dashboard → Deployments → Previous deployment → "Promote to Production"
```

**Or via CLI:**
```bash
vercel rollback
```

### Database Migration Rollback
```bash
# If a migration caused issues
supabase db rollback  # Reverts last migration

# Or manually revert
supabase migration repair --status reverted [migration_version]
```

### Feature Flag (for risky features)
Before shipping any major feature:
```typescript
// lib/flags.ts
export const flags = {
  WAIVER_WIRE_ENABLED: process.env.NEXT_PUBLIC_FF_WAIVERS === 'true',
  CHAT_ENABLED: process.env.NEXT_PUBLIC_FF_CHAT === 'true',
  SLEEPER_SYNC_ENABLED: process.env.NEXT_PUBLIC_FF_SLEEPER === 'true',
};

// In component:
if (!flags.WAIVER_WIRE_ENABLED) return null;
```

Set `NEXT_PUBLIC_FF_WAIVERS=false` in Vercel env to disable without deploy.

### Communication Template (if downtime > 30 minutes)
```
Status: We're experiencing issues with [feature]. Our team is actively working on a fix.
ETA: [time or "under investigation"]
Update: [every 30 min until resolved]
Resolved: [feature] is back up as of [time]. 

Post-mortem: We'll share a full breakdown of what happened and how we're preventing it.
```

Post to: Twitter/X @signalapp, in-app banner, email to active users if > 2 hours.
