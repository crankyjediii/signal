# Signal — User Flow Diagrams

**Last Updated:** March 2026

All flows use this notation:
- `[Screen]` — a page or modal
- `(Action)` — user action
- `{Condition}` — decision point / gate
- `→` — navigation
- `⤷` — sub-flow

---

## Table of Contents

1. [Onboarding & First Draft Flow](#1-onboarding--first-draft-flow)
2. [Returning User Weekly Flow](#2-returning-user-weekly-flow)
3. [Free Limit Hit → Upgrade Flow](#3-free-limit-hit--upgrade-flow)
4. [Guest Mode Flow](#4-guest-mode-flow)
5. [Draft Detail Flow](#5-draft-detail-flow)
6. [Post-Draft Grade Card Flow](#6-post-draft-grade-card-flow)
7. [In-Season Tools Flow](#7-in-season-tools-flow)
8. [Settings & Account Flow](#8-settings--account-flow)
9. [Edge Cases & Error States](#9-edge-cases--error-states)

---

## 1. Onboarding & First Draft Flow

### 1a. New User (Account Creation)

```
[Landing Page]
  (Click "Start my draft" or "Try for free")
    → [Signup Page]
      (Enter email + password OR click "Continue with Google")
        → {Google OAuth?}
          YES → [Google OAuth] → (Authorize) → [Email Confirmation Skipped]
          NO  → [Email sent] → (Click confirmation link) → [Email Confirmed]
        → [Onboarding Wizard — Step 1: League Settings]
          (Select scoring format: PPR / Half / Standard)
          (Select league size: 8/10/12/14/16)
          (Select draft type: Snake / 3rd Round Reversal)
          (Click "Next")
            → [Step 2: Draft Position]
              (Drag slider to pick position)
              (See pick preview update in real time)
              (Click "Next")
                → [Step 3: Roster Slots]
                  (Toggle position slots — defaults pre-filled)
                  (Click "Next")
                    → [Step 4: AI Tone]
                      (Select: Punchy / Analyst / Conversational)
                      (See example AI response update)
                      (Click "Start Draft")
                        → [Draft Board]
```

### 1b. New User — Guest Mode (no signup)

```
[Landing Page]
  (Click "Draft without signing up")
    → [Onboarding Wizard — same 4 steps]
      (Complete wizard)
        → [Draft Board — Guest Mode]
          ⤷ State stored in localStorage only
          ⤷ "Save your progress" banner shown at top
          
          (Draft completes or user clicks "End Draft")
            → [Grade Card — Guest]
              {User has account?}
                NO → [Grade card shown — letter grade only]
                     "Create a free account to save your draft and see your full breakdown"
                     (Click "Save my draft")
                       → [Signup] → [Grade card — full free view] → (Upgrade prompt)
                YES → [Grade card — full free or Pro view]
```

---

## 2. Returning User Weekly Flow

```
[Login] or (Auto session restore)
  → [Dashboard]
    ⤷ Shows: Week N, AI briefing card, roster, matchup, injury ticker
    
    {New week? AI briefing generated?}
      YES → Briefing card shows with new action items
      NO  → Last briefing shown with "Updated X hours ago"
    
    (Click action item in briefing card)
      → Routes to relevant tool:
        START/SIT item → [Start/Sit Tool] pre-loaded
        PICKUP item    → [Waiver Wire Tool] pre-loaded
        TRADE item     → [Trade Analyzer] pre-loaded
    
    (Click "AI Chat")
      → {Is Pro?}
          YES → [AI Chat] — current week thread loaded
          NO  → [AI Chat — Paywall Modal]
    
    (Click "Start/Sit")
      → [Start/Sit Tool]
          {Free user?}
            → Check usage_counts.start_sit_count_this_week
              0 used → Full lineup shown (1 query available)
              1 used → Paywall modal
    
    (Click "Trade")
      → [Trade Analyzer]
          {Free user?}
            Check trade_count_this_week
              < 2 → Tool available
              ≥ 2 → Paywall modal
    
    (Click "Waivers")
      → {Is Pro?}
          YES → [Waiver Wire Tool]
          NO  → [Paywall Modal]
```

---

## 3. Free Limit Hit → Upgrade Flow

### 3a. Draft Round 6 Gate

```
[Draft Board — Free User]
  (User's pick in Round 6)
    → [Upgrade Modal — Mid-Draft]
      Title: "Your draft isn't over"
      Body: "You've reached round 6. Upgrade to Pro to finish your draft and get picks through the last round."
      CTA Primary: "Upgrade for $7.99/mo"
      CTA Secondary: "See season pass ($39.99)"
      Link: "Maybe later — end draft here"
      
      (Click "Upgrade")
        → [Stripe Checkout — new tab]
          (Payment completes)
            → [Stripe webhook fires]
              → [user.subscription_tier = 'pro']
              → [Draft board — tab reopens or refreshes]
                → [Draft continues from Round 6]
      
      (Click "Maybe later")
        → [Draft ends at Round 5]
          → [Grade card — letter only]
            → Upgrade CTA shown
```

### 3b. Start/Sit Weekly Limit

```
[Start/Sit Tool — Free User]
  (User has used 1 query this week)
    → [Paywall Modal — Inline]
      Title: "You've used your free Start/Sit for this week"
      Body: "Pro members get full lineup analysis every week."
      CTA: "Upgrade to Pro"
      Link: "Come back next week"
      
      (Click "Upgrade") → [Stripe Checkout]
      (Click "Come back") → [Close modal]
```

### 3c. Trade Limit (2/week)

```
[Trade Analyzer — Free User]
  (User has used 2 analyses this week)
    → [Paywall Modal]
      Title: "You've used your 2 free trade analyses"
      CTA: "Upgrade to Pro for unlimited"
```

### 3d. Pro-Only Feature (Waiver Wire, AI Chat)

```
[User clicks Waiver Wire or AI Chat — Free User]
  → [Feature Preview Screen]
    Shows: blurred/dimmed version of the feature
    Overlay: "This is a Pro feature"
    Body: [Feature description + what they'd get]
    CTA: "Unlock with Pro"
```

---

## 4. Guest Mode Flow

```
[Landing Page]
  (User clicks "Try the draft now — no signup")
    → [Onboarding Wizard] (no auth required)
      → [Draft Board — Guest]
        State: localStorage key 'signal_guest_draft'
        Banner: "You're drafting as a guest — your progress won't be saved"
        
        (User drafts normally — all AI features work)
        
        {Session expires / user closes tab?}
          → localStorage preserves state
          → On return: "Resume your draft?" prompt shown
        
        (Draft ends)
          → [Grade Card — Guest]
            Shows: Letter grade ONLY
            Locked: Full breakdown, waiver targets, share image
            CTA: "Create a free account to see your full grade"
            
            (Click CTA)
              → [Signup — pre-fill email form]
                (Signup completes)
                  → Merge guest draft state to new account
                  → [Grade Card — full free view]
                    → Upgrade prompt shown
```

---

## 5. Draft Detail Flow

### Pick Flow (It's the user's turn)

```
[Draft Board]
  (Pick counter advances to user's turn)
    → "YOUR PICK!" badge animates in
    → AI Panel: loading spinner → picks stream in
    → Top pick highlighted as "TOP"
    
    {User selects AI top pick?}
      YES → (Click "Draft [Player Name]" button)
              → Player marked in list (strikethrough + dim)
              → Added to roster panel
              → Pick counter advances
              → AI panel shows "Waiting for next turn..."
              → {User's turn again?}
                  YES → New recommendations load automatically
                  NO  → Watching mode
      
      NO  → (User ignores AI rec, clicks "Other pick" on a different player)
              → Same flow but ai_recommended = false in DB
    
    (User clicks a pick card in AI panel to select it)
      → "Draft [Name]" button updates
      → (Click button) → same draft flow above
```

### Watching Mode (Not user's turn)

```
[Draft Board — Watching]
  AI Panel: shows "Round X · Picks until your turn: N"
  Shows next 3 players user might want (based on position needs)
  "Mark as drafted" available for any player
  
  (Someone picks a player user wanted)
    → Small toast: "CeeDee Lamb was drafted"
    → AI recs refresh automatically
```

### Undo Flow

```
[Draft Board]
  (Click "↩ Undo" button)
    → {Last pick was user's pick?}
        YES → Remove from roster panel
              Un-mark from player list
              Decrement pick counter
              Reload AI recs
        NO  → Un-mark last "other pick"
              Decrement pick counter
```

---

## 6. Post-Draft Grade Card Flow

```
[Draft Board]
  (All roster slots filled OR user clicks "End Draft")
    → [Loading Screen]
      "Analyzing your team..."
      (Claude API call: grade-card prompt)
      
    → [Grade Card Page]
      URL: /grade/[draftSessionId]
      
      {Is Pro?}
        YES → Full grade card:
                - Letter grade (animated reveal)
                - Verdict sentence
                - Projected pts/wk
                - Strengths section
                - Weaknesses section
                - Waiver wire targets
                - Position grade bars
                - Comparison vs. league average for pick position
              
              Share section:
                - "Download card" → html2canvas → PNG download
                - "Share on X" → pre-filled tweet
                - "Invite your league" → referral link
        
        NO  → Partial grade card:
                - Letter grade only (big, animated)
                - Verdict sentence
                - LOCKED: full breakdown blurred/hidden
                - CTA: "See your full grade — upgrade to Pro"
                - CTA 2: "Invite a leaguemate → get 1 month Pro free"
      
      (Click "Start a new draft")
        → {Free user?}
            Checks: draft_sessions_this_season >= 1
              YES → Paywall modal
              NO  → [Onboarding Wizard — prefilled with last config]
      
      (Click "Go to dashboard")
        → [Dashboard]
```

---

## 7. In-Season Tools Flow

### Start/Sit

```
[Start/Sit Tool]
  (Page loads)
    → Roster loads from DB (or manual entry if no sync)
    → Claude call: analyze full lineup for this week
    → Show: START/SIT/WATCH badges per player
    
    (Click player card)
      → Expanded reasoning shown
    
    (Filter: ALL / RB / WR / QB / TE)
      → Filter applied client-side, no new API call
    
    (Click "Refresh analysis")
      → New Claude call with latest injury data
```

### Trade Analyzer

```
[Trade Analyzer Tool]
  (Page loads with empty trade builder)
    
    (User adds player to "You Give" section)
      → Autocomplete from user's roster
    
    (User adds player to "You Get" section)
      → Autocomplete from all players (for non-synced) or opponent roster
    
    (Click "Analyze Trade")
      → Claude call: trade prompt
      → Show: ACCEPT / DECLINE / COUNTER verdict
      → Show: value bars
      → Show: reasoning
      → Show: counter suggestion if applicable
    
    (Click "Try Accept" / "Try Counter" buttons)
      → Re-prompt Claude with forced verdict
      → Show alternate framing
```

### Waiver Wire

```
[Waiver Wire Tool]
  (Page loads)
    → Claude call with roster + available players
    → Show: Top 5 recommendations
    
    (Click "+ Add" on a recommendation)
      → If synced: opens platform in new tab (Phase 3)
      → If manual: show "mark as added" confirmation
    
    (Click player card)
      → Expanded reasoning + drop suggestion shown
    
    (Filter: ALL / RB / WR / TE / Stream Only)
      → Re-call Claude with filter context
```

---

## 8. Settings & Account Flow

```
[Settings Page]
  Sections:
  - Profile (display name, avatar)
  - AI Tone (global default)
  - Leagues (list + add/edit/delete)
  - Notifications (toggle per type)
  - Subscription (plan, billing, cancel)
  - Account (change password, delete account)

[Subscription Section]
  {Free user?}
    → Shows: "Free plan" + upgrade CTA
  {Pro user?}
    → Shows: Plan type (monthly/season), renewal date
    → "Manage billing" → Stripe Customer Portal
    → "Cancel subscription" → Stripe cancel flow
      → Confirmation modal: "Your Pro access continues until [date]"

[Delete Account Flow]
  (Click "Delete Account")
    → Confirmation modal: "This will permanently delete your account and all data."
    → Type "DELETE" to confirm
    → All user data deleted (Supabase cascade)
    → Redirect to landing page
```

---

## 9. Edge Cases & Error States

### Draft Interruption

```
{User closes browser mid-draft}
  → Draft state auto-saved to DB every pick
  → On return to /draft/[sessionId]:
    "You have an unfinished draft from [date]. Resume?"
    [Resume] → Restores exactly where they left off
    [Start new] → Abandons old session, starts wizard
```

### AI Unavailable

```
{Claude API fails or times out}
  → Draft: "AI is taking longer than usual — your picks are saved. Try refreshing."
  → Do NOT block draft progression — user can still manually draft
  → Toast notification: "AI recommendations unavailable right now"
  → Retry button shown in AI panel
```

### Stripe Payment Failed

```
{Stripe webhook: invoice.payment_failed}
  → User receives email: "Payment failed — update your card"
  → 3-day grace period: Pro features still active
  → After 3 days: downgrade to free tier
  → In-app banner on every page: "Update your payment method"
```

### Rate Limit Hit

```
{User hits AI request rate limit}
  → Toast: "You've made a lot of requests today — please wait a moment"
  → Specific wait time shown if available
  → Draft continues without AI (manual mode)
```

### Referral Code Invalid

```
{User enters invalid referral code at signup}
  → Inline error: "That code doesn't exist or has expired"
  → Signup still completes — just without referral credit
```

### Free User Tries to Access Pro URL Directly

```
{Free user navigates to /tools/waivers or /chat directly}
  → Page loads
  → Feature content shown but blurred/locked
  → Upgrade modal shown automatically
  → Does NOT 404 or error — soft paywall only
```

### Draft Session Not Found

```
{User navigates to /draft/[invalid-id]}
  → 404 page: "Draft session not found"
  → CTA: "Start a new draft"
```

### Sync Failure (Phase 3)

```
{Platform API sync fails}
  → Toast: "Couldn't sync from ESPN — your roster may be out of date"
  → "Try again" button
  → Manual roster editing always available as fallback
  → Last successful sync timestamp shown
```
