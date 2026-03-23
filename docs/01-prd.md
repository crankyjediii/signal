# Signal — Product Requirements Document v1.0

**Status:** Active  
**Author:** Jimmy M.  
**Last Updated:** March 2026  
**Platform:** Web (Next.js) → Mobile (React Native, Phase 4)  
**North Star Metric:** Weekly Active Users completing at least one AI action

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Problem & Opportunity](#2-problem--opportunity)
3. [User Personas](#3-user-personas)
4. [Feature Specifications](#4-feature-specifications)
5. [Monetization](#5-monetization)
6. [Success Metrics](#6-success-metrics)
7. [UX Principles](#7-ux-principles)
8. [Phased Roadmap](#8-phased-roadmap)
9. [Risks & Mitigations](#9-risks--mitigations)
10. [Open Questions](#10-open-questions)
11. [Decision Log](#11-decision-log)

---

## 1. Product Overview

Signal is a web-first AI co-pilot that helps fantasy football players make better decisions — from the draft table through championship week. It sits **alongside** platforms like ESPN, Yahoo, Sleeper, and NFL.com rather than replacing them.

**Core insight:** Fantasy players don't lack data — they lack confident, personalized, actionable advice. Signal delivers that through a conversational AI layer (powered by the Claude API) that knows your specific roster, league settings, and scoring format.

**What Signal is:**
- A personalized AI advisor that knows your roster
- A draft assistant that gives real-time pick recommendations
- A weekly co-pilot for start/sit, trades, and waivers
- A viral moment generator (shareable grade cards)

**What Signal is not:**
- A fantasy platform (no leagues to create, no scoring engine)
- A data aggregator or rankings site
- A general sports AI

### Tech Stack Summary
- **Frontend:** Next.js + Tailwind CSS
- **Backend/DB:** Supabase (Postgres + Auth + Realtime)
- **AI:** Claude API (claude-sonnet-4-5)
- **Payments:** Stripe (web) + RevenueCat (mobile Phase 4)
- **Hosting:** Vercel
- **Analytics:** Posthog
- **Email:** Resend
- **Mobile (Phase 4):** React Native + Expo

---

## 2. Problem & Opportunity

### The Problem
60M+ fantasy football players in the US. Most rely on generic rankings from ESPN or Yahoo — massive, impersonal lists that don't know:
- Your pick position
- Your league's scoring format
- What you've already drafted
- Your specific roster needs

The result: millions of people making high-stakes weekly decisions with information that wasn't built for them. They lose. They blame luck. They churn.

### The Opportunity
A personalized AI advisor that knows your roster and gives you the same quality of advice a knowledgeable friend would — instantly, every week.

### Why Now
- LLM quality has crossed the threshold for confident, specific fantasy advice
- Claude API provides the reasoning and tone flexibility required
- Solo devs can ship this in weeks with current tooling
- No dominant AI-native fantasy tool exists yet
- The window to become the default AI layer in fantasy is open

### Market Size
- 60M+ fantasy football players in the US
- ~$9B fantasy sports market
- Average player spends $100-300/season on entry fees and tools
- Target: capture 1% of active players at $7.99/mo = $4.8M ARR

---

## 3. User Personas

### Persona 1: Competitive Kevin
- **Profile:** Plays 3+ leagues, does deep research, already uses FantasyPros or similar
- **Motivation:** Winning. Every edge matters.
- **Pain:** Too much data, not enough clear signal. Wants confidence, not noise.
- **Behavior:** Drafts on day 1, checks waivers every Tuesday, analyzes every trade
- **Value from Signal:** Analyst tone, detailed reasoning, edge cases, full lineup breakdown
- **Converts when:** Signal gives him an edge he didn't have before

### Persona 2: Casual Chris
- **Profile:** Plays 1 league, plays for fun and office bragging rights, limited time
- **Motivation:** Winning without studying
- **Pain:** Decision paralysis. Doesn't know who to start. Forgets to check waivers.
- **Behavior:** Checks the app Sunday morning, maybe Tuesday
- **Value from Signal:** Clear START/SIT verdicts, no jargon, fast answers
- **Converts when:** Signal makes his week dramatically easier

### Persona 3: Beginner Beth
- **Profile:** First or second season, joined a work league, intimidated
- **Motivation:** Not embarrassing herself, having fun
- **Pain:** No baseline knowledge. Feels lost at draft. Doesn't understand ADP.
- **Behavior:** Drafts with anxiety, checks the app when she's confused
- **Value from Signal:** Warm tone, plain English explanations, confidence building
- **Converts when:** She feels confident instead of lost

### Core Emotional Goal
Every user should leave each interaction feeling **confident** — like they have an unfair advantage over their league. Not overwhelmed, not uncertain. Confident.

---

## 4. Feature Specifications

### Phase 1: Draft Assistant (MVP)

#### 4.1 League Setup Wizard
**Priority:** P0  
**Effort:** S (3-5 days)

4-step onboarding wizard that collects all context Signal needs to make good recommendations.

**Step 1 — League Settings**
- Scoring format: PPR / Half-PPR / Standard
- League size: 8, 10, 12, 14, 16 teams
- Draft type: Snake / 3rd-Round Reversal

**Step 2 — Draft Position**
- Pick position (1–league size)
- Auto-generates pick preview for rounds 1–6
- Shows "you also pick X in round 2" helper

**Step 3 — Roster Slots**
- Configurable: QB, RB, WR, TE, FLEX, K, DST, Bench spots
- Defaults to standard ESPN/Yahoo configuration
- Each slot toggleable

**Step 4 — AI Tone**
- Punchy: short, direct, no explanation
- Analyst: data-rich, full reasoning
- Conversational: warm friend, natural language (default)

**Gates:**
- Free: 1 league saved
- Pro: up to 5 leagues

**Guest mode:** Full wizard available, state stored in localStorage, no save to DB. CTA to create account after draft ends.

---

#### 4.2 Live Draft Board
**Priority:** P0  
**Effort:** M (1–2 weeks)

Two-panel interface: player list (left) + AI recommendations + roster tracker (right).

**Player List Panel**
- ADP-sorted by default
- Columns: Rank, Position, Name, Team, Projected pts/wk, Bye week, Action
- Position filter tabs: ALL / QB / RB / WR / TE / K / DST
- Search: filters by player name in real time
- Injury indicators: Q (questionable), O (out), D (doubtful) — amber/red badges
- Drafted players: strikethrough + 28% opacity, still visible in list
- "My pick" row: left accent border in accent green

**Mark as Drafted**
- "Other pick" button on each row → marks as drafted (not your pick)
- "Draft [Name]" button in AI panel → marks as your pick + adds to roster
- Undo button: reverts last drafted mark
- Bulk entry mode: type "Saquon Barkley" to mark drafted quickly
- Keyboard shortcut: `U` to undo

**Pick Counter**
- Shows: Round X · Pick Y/Z
- "Your pick!" badge when it's user's turn (auto-calculated from position + snake order)
- Advances automatically as picks are marked

---

#### 4.3 AI Pick Recommendations
**Priority:** P0  
**Effort:** L (2 weeks)

**Trigger:** Auto-popup when it's the user's turn + on-demand "Get recommendation" button anytime.

**Free tier:** Top 1 recommendation + brief reason  
**Pro tier:** Top 3 recommendations + full reasoning per pick

**Recommendation card contains:**
- Player name + position + team
- ADP tag: STEAL / VALUE / REACH (based on current pick vs ADP)
- Position need score (injected from current roster state)
- AI reasoning paragraph (tone-adapted)
- Projected pts/wk

**Claude API call structure:**
```
System: You are an expert fantasy football analyst...
        League context: {scoring}, {size}, {draft_position}, {round}, {pick}
        Current roster: {drafted_players}
        Position needs: {needs_score}
        Available players: {top_20_available_by_adp}
        Tone: {user_tone_preference}

User: Who should I pick right now?

Response format: JSON with picks array
```

**Performance target:** < 3 seconds with streaming  
**Fallback:** If Claude API fails, show "AI unavailable — check connection" without crashing draft

**Tone variants:**
- Punchy: ≤ 25 words per pick
- Analyst: full reasoning with data points, 75–150 words
- Conversational: natural language, 40–80 words

---

#### 4.4 Post-Draft Grade Card
**Priority:** P0  
**Effort:** M (1 week)

Auto-generated immediately when draft completes (all roster slots filled or user clicks "End Draft").

**Free tier:** Letter grade only (A+/A/B+/B/C+/C/D)  
**Pro tier:** Full breakdown:

1. **Letter grade** — A+ through D with color coding
2. **Grade verdict** — 1-sentence summary (e.g. "Elite team. Your skill position depth is a weapon.")
3. **Projected avg pts/wk** — calculated from summed player projections ÷ starters
4. **Strengths** — 2–3 bullet points (AI-generated)
5. **Weaknesses / watch out for** — 1–2 bullet points (AI-generated)
6. **Position comparison** — bar chart showing your grade vs. avg for your pick position
7. **Waiver wire targets** — 3 early-season pickups to address weaknesses (AI-generated)

**Shareable card (Pro only):**
- Canvas-rendered image (browser-side, html2canvas)
- Includes: grade letter, team name, top 6 players, Signal watermark
- Download as PNG
- Share to X with pre-filled tweet text

**Referral CTA:**
- "Share Signal with your league — get 1 month Pro free for each person who joins"
- Unique referral link generated per user

---

### Phase 2: In-Season Suite

#### 4.5 Weekly Dashboard
**Priority:** P1  
**Effort:** M (1–2 weeks)

The primary home screen from Week 1 through playoffs.

**Components:**
- AI Briefing Card (top): 3–5 action items for the week, AI-generated Tuesday morning
- Roster panel: all starters with START/SIT/WATCH badges
- Matchup widget: projected score vs. opponent, win probability
- Injury ticker: only user's players, updated from data source
- Record + playoff odds tracker
- Quick-access buttons: Chat, Start/Sit, Trade, Waivers

**Data sync:** Pulls roster from platform API (Sleeper first, Phase 3). Manual fallback always available.

---

#### 4.6 AI Chat
**Priority:** P1  
**Effort:** M (1 week)  
**Gate:** Pro only

Persistent conversational thread, one per league per week.

**Context injected every session:**
- Full roster with projected points
- Current week matchup + opponent roster
- Injury report for user's players
- Current waiver wire top pickups
- User's record and playoff position

**Pre-seeded quick prompts:**
- "Who should I start this week?"
- "Best waiver pickups for my roster?"
- "What are my biggest weaknesses?"
- "How are my playoff odds looking?"
- "Should I accept this trade?"

**Behavior:**
- Maintains context within a thread (follow-up questions work)
- Thread resets each new week
- Previous week threads are read-only (archived)
- Free users see the UI but hit a paywall on first message

---

#### 4.7 Start / Sit Advisor
**Priority:** P1  
**Effort:** S (3–5 days)

**Free tier:** 1 player query per week  
**Pro tier:** Full lineup analysis

**Output per player:**
- START / SIT / WATCH verdict (colored badge)
- Matchup context (opponent, O/U, home/away)
- AI reasoning (tone-adapted)
- Projected points for the week

**Filter:** ALL / QB / RB / WR / TE

---

#### 4.8 Trade Analyzer
**Priority:** P1  
**Effort:** S (3–5 days)

**Free tier:** 2 analyses per week  
**Pro tier:** Unlimited

**Input:** You give [players] / You get [players] — multi-player support

**Output:**
- ACCEPT / DECLINE / COUNTER verdict
- AI reasoning paragraph
- Value comparison bars (you give vs. you get)
- Counter-offer suggestion (if COUNTER)

---

#### 4.9 Waiver Wire Advisor
**Priority:** P1  
**Effort:** M (1 week)  
**Gate:** Pro only

**Output:** Top 5 personalized pickup recommendations

**Per recommendation:**
- Player name, position, team, availability %
- AI reasoning (why for YOUR roster specifically)
- Stream vs. Hold flag
- Who to drop suggestion
- Projected points

---

#### 4.10 Notifications
**Priority:** P1  
**Effort:** S (web push via service worker)

**Types:**
- Injury alert: your player just got injured or listed Q/O
- Weekly briefing: Tuesday morning — "Your Week X briefing is ready"
- Waiver deadline: Wednesday 11pm reminder
- Trade received: someone sent you a trade (Phase 3 with platform API)

**Opt-in per category**  
**Channels:** Web push (Phase 2) → Email (Phase 2) → Mobile push (Phase 4)

---

## 5. Monetization

### Tier Structure

| Feature | Free | Pro ($7.99/mo or $39.99/season) |
|---|---|---|
| Draft sessions | 1/season, rounds 1–5 | Unlimited, all rounds |
| AI picks per turn | Top 1 | Top 3 + full reasoning |
| AI tone selection | Conversational only | All 3 tones |
| Post-draft grade | Letter only | Full 5-section breakdown |
| Shareable grade card | No | Yes |
| Start/Sit | 1 player/week | Full lineup |
| Trade Analyzer | 2/week | Unlimited |
| Waiver Advisor | No | Yes |
| AI Chat | No | Yes |
| API roster sync | No | Yes |
| Saved leagues | 1 | Up to 5 |
| Notifications | Injury alerts only | All types |

### Pricing Rationale
- $7.99/mo is impulse-friendly — less than one coffee
- $39.99/season is the anchor — pitched as "best value," saves $16 vs monthly
- Season pass only available July–August (pre-season urgency)
- Both options presented at every paywall

### Primary Conversion Moments
1. **Post-draft grade card** — emotional peak, full breakdown is Pro-only
2. **Round 6 of free draft** — "Upgrade to continue your draft"
3. **Start/Sit week 2** — free user hits their 1/week limit during a meaningful decision
4. **Waiver wire Tuesday** — free user can't access the advisor
5. **AI Chat** — free user tries to chat, hits paywall

### Referral Program
- Pro users get a unique referral link
- Each signup through link = 1 free month added to referrer's account
- Referred user gets 2 weeks Pro free (no credit card required)

---

## 6. Success Metrics

### North Star Metric
**Weekly Active Users completing at least one AI action**

Captures both draft and in-season engagement in a single number. An "AI action" = any of: draft pick recommendation, grade card generated, start/sit query, trade analysis, chat message, waiver recommendation.

### Phase 1 Targets (8 weeks post-launch)

| Metric | Target | Notes |
|---|---|---|
| Draft sessions completed | 500 | Total |
| AI acceptance rate | > 60% | % who take the top AI pick |
| Grade card view rate | > 80% | % who view post-draft summary |
| Grade card share rate (Pro) | > 15% | Viral signal |
| Guest → Account conversion | > 25% | Within 24h of draft |
| Free → Pro conversion | > 3% | Post-draft |
| Draft completion rate | > 85% | Don't lose users mid-draft |

### Phase 2 Targets (End of 2026 NFL Season)

| Metric | Target | Notes |
|---|---|---|
| WAU AI actions (NSM) | 40% | Of all registered users |
| AI Chat msgs/Pro user/week | > 3 | Engagement depth |
| Start/Sit follow rate | > 55% | Tracked via roster sync |
| Pro conversion rate | > 8% | All-time free → Pro |
| Referral rate | > 0.3 | Referrals per Pro user |
| MRR | $10K+ | By January 2027 |
| Churn rate | < 8%/mo | Pro subscribers |

---

## 7. UX Principles

1. **One answer, not ten options.** Signal gives a recommendation, not a list of considerations. Confidence is the product.
2. **Speed over completeness.** A good answer in 2 seconds beats a great answer in 8 seconds. Stream everything.
3. **Context is king.** Every AI response must feel like it knows the user's roster. Generic answers are product failures.
4. **Earn the paywall.** Free users must get genuine value before hitting a limit. They should feel the absence, not be blocked at the door.
5. **Viral by design.** Every major moment (draft grade, big win) should have a natural sharing hook.
6. **Never make users re-explain.** Roster context is injected automatically. Never ask "what position do you need?"

---

## 8. Phased Roadmap

### Phase 0 — Foundation (Week 1)
- Next.js project setup + Tailwind
- Supabase project + schema migration
- Stripe products + webhook setup
- Claude API integration + test call
- Vercel deployment pipeline
- Design system / component library

### Phase 1 — Draft Assistant MVP (Weeks 2–4)
- League setup wizard
- Draft board (manual pick entry)
- AI pick recommendations (Claude)
- Post-draft grade card
- Free/Pro gating
- Guest mode
- Landing page
- First 10 users

### Phase 1.5 — Polish + Growth (Week 4–5)
- Referral system
- Shareable grade card image (html2canvas)
- SEO meta tags + OG images
- Basic analytics (Posthog)
- Error monitoring (Sentry)

### Phase 2 — In-Season Suite (Weeks 5–10)
- Weekly dashboard
- Start/Sit Advisor
- Trade Analyzer
- Waiver Wire Advisor (Pro)
- AI Chat (Pro)
- Web push notifications
- Weekly briefing card

### Phase 3 — Platform Integrations (Weeks 11–14)
- Sleeper API: auto-sync roster, injuries, waivers
- ESPN API integration
- Yahoo Fantasy API
- Transactional email (Resend): injury alerts, weekly digest
- In-app notification system

### Phase 4 — Mobile (Weeks 15–18)
- React Native + Expo
- iOS + Android
- RevenueCat for IAP
- Native push notifications
- App Store + Play Store submission

### Phase 5 — Expansion (Post-Season)
- NBA fantasy support
- MLB fantasy support
- Keeper/dynasty league features
- League-level analytics (compare vs leaguemates)
- Public draft leaderboard (opt-in)

---

## 9. Risks & Mitigations

| Risk | Severity | Description | Mitigation |
|---|---|---|---|
| AI advice quality | High | Bad recommendations erode trust fast | Human QA of sample outputs pre-launch. Clear "AI estimate" framing. Prompt iteration in staging. |
| Claude API costs | Medium | High free-tier volume before conversion | Free tier hard limits. Context window kept tight. Monitor cost/user weekly. Alert at $0.10/user/day. |
| Fantasy platform API breakage | Medium | ESPN/Yahoo APIs are unofficial | Phase 1 manual entry only. Phase 3 starts with Sleeper (official). ESPN/Yahoo have fallback to manual. |
| Seasonal usage cliff | Medium | NFL-only = ~5 months peak | NBA/MLB Phase 5. Email nurture between seasons. Keeper/dynasty extends off-season. |
| Stripe/payment issues | Low | Failed payments, fraud | Stripe Radar enabled. Grace period on failed renewals (3 days). Clear billing communication. |
| Competition from ESPN/Yahoo | Low | Platforms ship their own AI | They're slow to ship. Third-party tools have won in fantasy for 15 years. Speed + quality is the moat. |

---

## 10. Open Questions

1. **AI tone: global setting or per-tool?** Currently global (set in onboarding, changeable in settings). Should specific tools (Trade Analyzer, Chat) have their own tone override?

2. **Keeper/dynasty leagues in Phase 1?** Current plan: not supported. But it's a vocal segment. If we add, it requires dynasty rankings, contract values, and a different draft flow.

3. **Free tier round limit: 5 rounds or scaled by league size?** Currently hard-coded at 5. A 16-team league completes 5 rounds much faster. Consider: scale to 30% of total rounds?

4. **Grade card rendering: html2canvas or server screenshot?** html2canvas is simpler and faster to ship. Puppeteer/Playwright on the server produces more consistent cross-browser output but adds Vercel function complexity.

5. **Public draft leaderboard: opt-in or opt-out?** Opt-in is privacy-first but limits the viral surface. Opt-out maximizes growth but may alienate Beginner Beth.

6. **Should we support mock drafts?** High request volume but unclear conversion path. Users who mock draft on Signal but real-draft on ESPN never use in-season features. Parking for Phase 2.

---

## 11. Decision Log

| Decision | Choice | Rationale | Date |
|---|---|---|---|
| MVP scope | Draft Assistant first | Highest emotional moment. Low complexity. Viral grade card creates immediate growth loop. | Mar 2026 |
| Platform | Web first, mobile Phase 4 | Faster to ship. No App Store delays. Drafts happen on desktop. | Mar 2026 |
| AI engine | Claude API (claude-sonnet-4-5) | Best reasoning for nuanced fantasy analysis. Tone flexibility. Safety defaults. | Mar 2026 |
| Pick tracking Phase 1 | Manual entry | API integrations are fragile. Manual gets product shipped. Sync added Phase 3. | Mar 2026 |
| Pricing | Freemium $7.99/mo or $39.99/season | Low barrier to try. Season pass anchors better value. Competitive with FantasyPros. | Mar 2026 |
| First platform API | Sleeper | Official API, developer-friendly, growing platform. Better than unofficial ESPN scraping. | Mar 2026 |
| Target users | All three personas equally | League virality requires everyone in a league to use it. Targeting Kevin only kills word-of-mouth from Beth. | Mar 2026 |
| App name | Signal | Clean, one word, not try-hard, works beyond football, implies cutting through noise. | Mar 2026 |
| DB + Auth | Supabase | Postgres + Auth + Realtime in one. Row-level security built in. Good free tier for launch. | Mar 2026 |
| Analytics | Posthog | Self-hostable, generous free tier, good session replay, easy React integration. | Mar 2026 |
