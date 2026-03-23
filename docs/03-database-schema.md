# Signal — Database Schema

**Database:** Supabase (Postgres 15)  
**Last Updated:** March 2026

All tables have Row Level Security (RLS) enabled. All timestamps are `timestamptz` and default to `now()`.

---

## Table of Contents

1. [Entity Relationship Overview](#1-entity-relationship-overview)
2. [Tables](#2-tables)
3. [Row Level Security Policies](#3-row-level-security-policies)
4. [Indexes](#4-indexes)
5. [Functions & Triggers](#5-functions--triggers)
6. [Enums](#6-enums)
7. [Full Migration SQL](#7-full-migration-sql)
8. [Seed Data](#8-seed-data)

---

## 1. Entity Relationship Overview

```
users
  ├── leagues (1:many)
  │     └── draft_sessions (1:many)
  │           └── draft_picks (1:many)
  ├── subscriptions (1:1)
  ├── usage_counts (1:1)
  ├── referrals (1:many as referrer)
  ├── chat_threads (1:many)
  │     └── chat_messages (1:many)
  └── notifications (1:many)

players (global, no user relationship)
  └── draft_picks → players (many:1)

grade_cards
  └── draft_sessions → grade_cards (1:1)
```

---

## 2. Tables

### `users`
Extends Supabase `auth.users`. Created automatically via trigger on signup.

```sql
create table public.users (
  id                      uuid primary key references auth.users(id) on delete cascade,
  email                   text not null,
  display_name            text,
  avatar_url              text,
  subscription_tier       text not null default 'free' check (subscription_tier in ('free', 'pro')),
  stripe_customer_id      text unique,
  referral_code           text unique not null default generate_referral_code(),
  referred_by             uuid references public.users(id),
  onboarding_completed    boolean not null default false,
  default_tone            text not null default 'conversational' check (default_tone in ('punchy', 'analyst', 'conversational')),
  created_at              timestamptz not null default now(),
  updated_at              timestamptz not null default now()
);
```

---

### `subscriptions`
Tracks Stripe subscription state.

```sql
create table public.subscriptions (
  id                      uuid primary key default gen_random_uuid(),
  user_id                 uuid not null unique references public.users(id) on delete cascade,
  stripe_subscription_id  text unique,
  stripe_price_id         text,
  status                  text not null check (status in ('active', 'canceled', 'past_due', 'trialing', 'paused')),
  plan_type               text check (plan_type in ('monthly', 'season')),
  current_period_start    timestamptz,
  current_period_end      timestamptz,
  cancel_at_period_end    boolean not null default false,
  trial_end               timestamptz,
  created_at              timestamptz not null default now(),
  updated_at              timestamptz not null default now()
);
```

---

### `usage_counts`
Tracks free-tier usage limits per user. Reset weekly/seasonally via cron.

```sql
create table public.usage_counts (
  id                          uuid primary key default gen_random_uuid(),
  user_id                     uuid not null unique references public.users(id) on delete cascade,
  -- Draft usage
  draft_sessions_this_season  int not null default 0,
  -- Weekly resets (reset every Tuesday 12:00 AM UTC)
  start_sit_count_this_week   int not null default 0,
  trade_count_this_week       int not null default 0,
  week_reset_at               timestamptz not null default now(),
  -- Lifetime
  total_ai_actions            int not null default 0,
  created_at                  timestamptz not null default now(),
  updated_at                  timestamptz not null default now()
);
```

---

### `leagues`
User's configured leagues. Each league has its own settings and roster.

```sql
create table public.leagues (
  id                  uuid primary key default gen_random_uuid(),
  user_id             uuid not null references public.users(id) on delete cascade,
  name                text not null default 'My League',
  platform            text check (platform in ('espn', 'yahoo', 'sleeper', 'nfl', 'manual')) default 'manual',
  platform_league_id  text,                  -- External league ID for API sync
  scoring_format      text not null check (scoring_format in ('ppr', 'half_ppr', 'standard')),
  league_size         int not null check (league_size between 8 and 20),
  draft_type          text not null check (draft_type in ('snake', 'third_round_reversal')) default 'snake',
  -- Roster slots
  roster_qb           int not null default 1,
  roster_rb           int not null default 2,
  roster_wr           int not null default 2,
  roster_te           int not null default 1,
  roster_flex         int not null default 1,
  roster_k            int not null default 1,
  roster_dst          int not null default 1,
  roster_bench        int not null default 6,
  -- Sync
  last_synced_at      timestamptz,
  season              int not null default 2026,
  is_active           boolean not null default true,
  created_at          timestamptz not null default now(),
  updated_at          timestamptz not null default now()
);
```

---

### `rosters`
Current in-season roster for each league (Phase 2+). Updated via API sync or manually.

```sql
create table public.rosters (
  id          uuid primary key default gen_random_uuid(),
  league_id   uuid not null references public.leagues(id) on delete cascade,
  user_id     uuid not null references public.users(id) on delete cascade,
  player_id   text not null references public.players(id),
  slot        text check (slot in ('QB', 'RB', 'WR', 'TE', 'FLEX', 'K', 'DST', 'BN', 'IR')),
  acquired_at timestamptz,
  created_at  timestamptz not null default now(),
  unique (league_id, player_id)
);
```

---

### `draft_sessions`
One record per draft attempt (a user can have multiple drafts for the same league).

```sql
create table public.draft_sessions (
  id                  uuid primary key default gen_random_uuid(),
  user_id             uuid not null references public.users(id) on delete cascade,
  league_id           uuid references public.leagues(id) on delete set null,
  -- Config (snapshot at draft time)
  scoring_format      text not null,
  league_size         int not null,
  draft_type          text not null,
  draft_position      int not null,
  tone                text not null default 'conversational',
  -- State
  status              text not null default 'in_progress' check (status in ('in_progress', 'completed', 'abandoned')),
  current_round       int not null default 1,
  current_pick        int not null default 1,
  season              int not null default 2026,
  -- Guest mode
  is_guest            boolean not null default false,
  -- Timestamps
  started_at          timestamptz not null default now(),
  completed_at        timestamptz,
  created_at          timestamptz not null default now(),
  updated_at          timestamptz not null default now()
);
```

---

### `draft_picks`
Every pick made during a draft session (both user's picks and others').

```sql
create table public.draft_picks (
  id                uuid primary key default gen_random_uuid(),
  draft_session_id  uuid not null references public.draft_sessions(id) on delete cascade,
  player_id         text not null references public.players(id),
  round             int not null,
  pick_number       int not null,             -- Overall pick number
  pick_in_round     int not null,             -- Pick number within round
  is_user_pick      boolean not null default false,
  ai_recommended    boolean not null default false,  -- Was this the AI's top pick?
  ai_pick_rank      int,                      -- What rank did AI give this player (1, 2, 3)
  created_at        timestamptz not null default now(),
  unique (draft_session_id, round, pick_in_round)
);
```

---

### `grade_cards`
Post-draft grade card, generated once per draft session.

```sql
create table public.grade_cards (
  id                  uuid primary key default gen_random_uuid(),
  draft_session_id    uuid not null unique references public.draft_sessions(id) on delete cascade,
  user_id             uuid not null references public.users(id) on delete cascade,
  grade               text not null check (grade in ('A+', 'A', 'B+', 'B', 'C+', 'C', 'D')),
  verdict             text not null,
  projected_pts_avg   numeric(5,1),
  strengths           text[] not null default '{}',
  weaknesses          text[] not null default '{}',
  waiver_targets      jsonb not null default '[]',   -- [{player_id, reason, priority}]
  position_grades     jsonb not null default '{}',   -- {QB: 'A', RB: 'B+', ...}
  share_image_url     text,                          -- Supabase Storage URL
  share_count         int not null default 0,
  created_at          timestamptz not null default now()
);
```

---

### `players`
Global player pool. Updated from data source periodically (not user-specific).

```sql
create table public.players (
  id                  text primary key,              -- e.g. "sleeper_12345" or "signal_qb_lamar"
  name                text not null,
  first_name          text,
  last_name           text,
  position            text not null check (position in ('QB', 'RB', 'WR', 'TE', 'K', 'DST')),
  team                text,                          -- Team abbreviation e.g. "PHI"
  team_full           text,                          -- Full team name
  jersey_number       int,
  headshot_url        text,
  -- ADP data
  adp_ppr             numeric(5,1),
  adp_half_ppr        numeric(5,1),
  adp_standard        numeric(5,1),
  -- Projections
  projected_pts_ppr       numeric(5,1),
  projected_pts_half_ppr  numeric(5,1),
  projected_pts_standard  numeric(5,1),
  -- Schedule
  bye_week            int,
  -- Status
  injury_status       text check (injury_status in ('Q', 'D', 'O', 'IR', null)),
  injury_description  text,
  -- Meta
  is_active           boolean not null default true,
  season              int not null default 2026,
  last_updated        timestamptz not null default now(),
  created_at          timestamptz not null default now()
);
```

---

### `chat_threads`
One thread per league per week per user.

```sql
create table public.chat_threads (
  id          uuid primary key default gen_random_uuid(),
  user_id     uuid not null references public.users(id) on delete cascade,
  league_id   uuid references public.leagues(id) on delete set null,
  week        int not null,
  season      int not null default 2026,
  title       text not null default 'Week chat',
  is_archived boolean not null default false,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  unique (user_id, league_id, week, season)
);
```

---

### `chat_messages`
Individual messages in a thread.

```sql
create table public.chat_messages (
  id          uuid primary key default gen_random_uuid(),
  thread_id   uuid not null references public.chat_threads(id) on delete cascade,
  role        text not null check (role in ('user', 'assistant')),
  content     text not null,
  created_at  timestamptz not null default now()
);
```

---

### `weekly_briefings`
AI-generated weekly briefing card, generated Tuesday morning via cron.

```sql
create table public.weekly_briefings (
  id              uuid primary key default gen_random_uuid(),
  user_id         uuid not null references public.users(id) on delete cascade,
  league_id       uuid not null references public.leagues(id) on delete cascade,
  week            int not null,
  season          int not null default 2026,
  action_items    jsonb not null default '[]',   -- [{type, priority, text, player_id?}]
  generated_at    timestamptz not null default now(),
  unique (user_id, league_id, week, season)
);
```

---

### `referrals`
Tracks referral usage and rewards.

```sql
create table public.referrals (
  id                  uuid primary key default gen_random_uuid(),
  referrer_id         uuid not null references public.users(id),
  referred_id         uuid not null unique references public.users(id),
  referral_code       text not null,
  status              text not null default 'pending' check (status in ('pending', 'completed', 'rewarded')),
  reward_months       int not null default 1,
  reward_applied_at   timestamptz,
  created_at          timestamptz not null default now()
);
```

---

### `notifications`
User notification preferences and sent notifications log.

```sql
create table public.notification_preferences (
  id                    uuid primary key default gen_random_uuid(),
  user_id               uuid not null unique references public.users(id) on delete cascade,
  injury_alerts         boolean not null default true,
  weekly_briefing       boolean not null default true,
  waiver_deadline       boolean not null default true,
  trade_received        boolean not null default false,
  push_endpoint         text,    -- Web Push subscription endpoint
  push_keys             jsonb,   -- {p256dh, auth}
  created_at            timestamptz not null default now(),
  updated_at            timestamptz not null default now()
);
```

---

## 3. Row Level Security Policies

```sql
-- Enable RLS on all tables
alter table public.users enable row level security;
alter table public.subscriptions enable row level security;
alter table public.usage_counts enable row level security;
alter table public.leagues enable row level security;
alter table public.rosters enable row level security;
alter table public.draft_sessions enable row level security;
alter table public.draft_picks enable row level security;
alter table public.grade_cards enable row level security;
alter table public.chat_threads enable row level security;
alter table public.chat_messages enable row level security;
alter table public.weekly_briefings enable row level security;
alter table public.referrals enable row level security;
alter table public.notification_preferences enable row level security;

-- players table is public read, admin write only
alter table public.players enable row level security;
create policy "Players are publicly readable"
  on public.players for select using (true);

-- users: own row only
create policy "Users can view own profile"
  on public.users for select using (auth.uid() = id);
create policy "Users can update own profile"
  on public.users for update using (auth.uid() = id);

-- subscriptions: own row only
create policy "Users can view own subscription"
  on public.subscriptions for select using (auth.uid() = user_id);

-- usage_counts: own row only
create policy "Users can view own usage"
  on public.usage_counts for select using (auth.uid() = user_id);

-- leagues: own rows only
create policy "Users can CRUD own leagues"
  on public.leagues for all using (auth.uid() = user_id);

-- rosters: own rows only
create policy "Users can CRUD own rosters"
  on public.rosters for all using (auth.uid() = user_id);

-- draft_sessions: own rows only
create policy "Users can CRUD own draft sessions"
  on public.draft_sessions for all using (auth.uid() = user_id);

-- draft_picks: via draft_session ownership
create policy "Users can CRUD picks in own draft sessions"
  on public.draft_picks for all
  using (
    exists (
      select 1 from public.draft_sessions
      where id = draft_session_id and user_id = auth.uid()
    )
  );

-- grade_cards: own rows only
create policy "Users can view own grade cards"
  on public.grade_cards for select using (auth.uid() = user_id);
create policy "Users can insert own grade cards"
  on public.grade_cards for insert with check (auth.uid() = user_id);

-- chat_threads: own rows only
create policy "Users can CRUD own chat threads"
  on public.chat_threads for all using (auth.uid() = user_id);

-- chat_messages: via thread ownership
create policy "Users can CRUD messages in own threads"
  on public.chat_messages for all
  using (
    exists (
      select 1 from public.chat_threads
      where id = thread_id and user_id = auth.uid()
    )
  );

-- weekly_briefings: own rows only
create policy "Users can view own briefings"
  on public.weekly_briefings for select using (auth.uid() = user_id);

-- referrals: can view as referrer or referred
create policy "Users can view own referrals"
  on public.referrals for select
  using (auth.uid() = referrer_id or auth.uid() = referred_id);

-- notification_preferences: own row only
create policy "Users can CRUD own notification preferences"
  on public.notification_preferences for all using (auth.uid() = user_id);
```

---

## 4. Indexes

```sql
-- Performance indexes for common queries
create index idx_leagues_user_id on public.leagues(user_id);
create index idx_leagues_active on public.leagues(user_id, is_active);
create index idx_draft_sessions_user_id on public.draft_sessions(user_id);
create index idx_draft_sessions_status on public.draft_sessions(user_id, status);
create index idx_draft_picks_session on public.draft_picks(draft_session_id);
create index idx_draft_picks_player on public.draft_picks(player_id);
create index idx_grade_cards_session on public.grade_cards(draft_session_id);
create index idx_grade_cards_user on public.grade_cards(user_id);
create index idx_chat_threads_user_league_week on public.chat_threads(user_id, league_id, week, season);
create index idx_chat_messages_thread on public.chat_messages(thread_id, created_at);
create index idx_rosters_league on public.rosters(league_id);
create index idx_players_position on public.players(position);
create index idx_players_adp_ppr on public.players(adp_ppr) where is_active = true;
create index idx_weekly_briefings_user_week on public.weekly_briefings(user_id, league_id, week, season);
create index idx_referrals_code on public.referrals(referral_code);
```

---

## 5. Functions & Triggers

### `generate_referral_code()`
Generates a unique 8-character referral code.

```sql
create or replace function generate_referral_code()
returns text as $$
declare
  chars text := 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
  result text := '';
  i int;
begin
  for i in 1..8 loop
    result := result || substr(chars, floor(random() * length(chars) + 1)::int, 1);
  end loop;
  return result;
end;
$$ language plpgsql;
```

### Trigger: Create user profile on signup
```sql
create or replace function handle_new_user()
returns trigger as $$
begin
  insert into public.users (id, email, display_name)
  values (
    new.id,
    new.email,
    coalesce(new.raw_user_meta_data->>'full_name', split_part(new.email, '@', 1))
  );
  
  insert into public.usage_counts (user_id)
  values (new.id);
  
  insert into public.notification_preferences (user_id)
  values (new.id);
  
  return new;
end;
$$ language plpgsql security definer;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function handle_new_user();
```

### Trigger: Update `updated_at` on all tables
```sql
create or replace function update_updated_at()
returns trigger as $$
begin
  new.updated_at = now();
  return new;
end;
$$ language plpgsql;

-- Apply to all relevant tables
create trigger update_users_updated_at before update on public.users
  for each row execute function update_updated_at();
create trigger update_leagues_updated_at before update on public.leagues
  for each row execute function update_updated_at();
create trigger update_draft_sessions_updated_at before update on public.draft_sessions
  for each row execute function update_updated_at();
-- (repeat for subscriptions, usage_counts, chat_threads, notification_preferences)
```

### Function: Reset weekly usage counts
Run via Supabase cron every Tuesday at 12:00 AM UTC.

```sql
create or replace function reset_weekly_usage()
returns void as $$
begin
  update public.usage_counts
  set 
    start_sit_count_this_week = 0,
    trade_count_this_week = 0,
    week_reset_at = now();
end;
$$ language plpgsql security definer;
```

### Function: Get user entitlements
```sql
create or replace function get_user_entitlements(p_user_id uuid)
returns jsonb as $$
declare
  v_tier text;
  v_usage record;
begin
  select subscription_tier into v_tier
  from public.users where id = p_user_id;
  
  select * into v_usage
  from public.usage_counts where user_id = p_user_id;
  
  return jsonb_build_object(
    'tier', v_tier,
    'is_pro', v_tier = 'pro',
    'draft_sessions_remaining', case when v_tier = 'pro' then -1 else greatest(0, 1 - v_usage.draft_sessions_this_season) end,
    'start_sit_remaining', case when v_tier = 'pro' then -1 else greatest(0, 1 - v_usage.start_sit_count_this_week) end,
    'trade_remaining', case when v_tier = 'pro' then -1 else greatest(0, 2 - v_usage.trade_count_this_week) end
  );
end;
$$ language plpgsql security definer;
```

---

## 6. Enums

Rather than Postgres enums (which are hard to alter), we use `check` constraints. Valid values:

| Column | Valid Values |
|---|---|
| `users.subscription_tier` | `'free'`, `'pro'` |
| `users.default_tone` | `'punchy'`, `'analyst'`, `'conversational'` |
| `leagues.platform` | `'espn'`, `'yahoo'`, `'sleeper'`, `'nfl'`, `'manual'` |
| `leagues.scoring_format` | `'ppr'`, `'half_ppr'`, `'standard'` |
| `leagues.draft_type` | `'snake'`, `'third_round_reversal'` |
| `draft_sessions.status` | `'in_progress'`, `'completed'`, `'abandoned'` |
| `draft_picks.role` | inherits from session |
| `chat_messages.role` | `'user'`, `'assistant'` |
| `players.position` | `'QB'`, `'RB'`, `'WR'`, `'TE'`, `'K'`, `'DST'` |
| `players.injury_status` | `'Q'`, `'D'`, `'O'`, `'IR'`, `null` |
| `grade_cards.grade` | `'A+'`, `'A'`, `'B+'`, `'B'`, `'C+'`, `'C'`, `'D'` |
| `subscriptions.status` | `'active'`, `'canceled'`, `'past_due'`, `'trialing'`, `'paused'` |
| `subscriptions.plan_type` | `'monthly'`, `'season'` |
| `referrals.status` | `'pending'`, `'completed'`, `'rewarded'` |
| `rosters.slot` | `'QB'`, `'RB'`, `'WR'`, `'TE'`, `'FLEX'`, `'K'`, `'DST'`, `'BN'`, `'IR'` |

---

## 7. Full Migration SQL

Save as `supabase/migrations/20260301000000_initial_schema.sql`

```sql
-- Enable UUID extension
create extension if not exists "uuid-ossp";

-- [All CREATE TABLE statements from Section 2 above, in dependency order:]
-- 1. players (no dependencies)
-- 2. users (depends on auth.users)
-- 3. subscriptions
-- 4. usage_counts
-- 5. leagues
-- 6. rosters
-- 7. draft_sessions
-- 8. draft_picks
-- 9. grade_cards
-- 10. chat_threads
-- 11. chat_messages
-- 12. weekly_briefings
-- 13. referrals
-- 14. notification_preferences

-- [All RLS policies from Section 3]
-- [All indexes from Section 4]
-- [All functions and triggers from Section 5]
```

---

## 8. Seed Data

Save as `supabase/seed.sql`. Used for local development.

```sql
-- Seed players for local dev
-- Run: supabase db reset (applies migrations + seed)

insert into public.players (id, name, first_name, last_name, position, team, adp_ppr, adp_half_ppr, adp_standard, projected_pts_ppr, bye_week, season) values
('signal_rb_saquon', 'Saquon Barkley', 'Saquon', 'Barkley', 'RB', 'PHI', 1.2, 1.2, 1.1, 24.8, 5, 2026),
('signal_wr_ceedee', 'CeeDee Lamb', 'CeeDee', 'Lamb', 'WR', 'DAL', 1.5, 1.6, 1.8, 24.2, 7, 2026),
('signal_rb_breece', 'Breece Hall', 'Breece', 'Hall', 'RB', 'NYJ', 2.2, 2.1, 2.0, 23.1, 12, 2026),
('signal_wr_chase', 'Ja''Marr Chase', 'Ja''Marr', 'Chase', 'WR', 'CIN', 2.4, 2.5, 2.8, 22.8, 6, 2026),
('signal_qb_lamar', 'Lamar Jackson', 'Lamar', 'Jackson', 'QB', 'BAL', 3.1, 3.0, 2.9, 26.4, 14, 2026),
('signal_wr_tyreek', 'Tyreek Hill', 'Tyreek', 'Hill', 'WR', 'MIA', 3.4, 3.5, 3.8, 21.6, 10, 2026),
('signal_rb_mccaffrey', 'Christian McCaffrey', 'Christian', 'McCaffrey', 'RB', 'SF', 3.6, 3.5, 3.3, 21.1, 9, 2026),
('signal_wr_adams', 'Davante Adams', 'Davante', 'Adams', 'WR', 'LV', 4.2, 4.3, 4.5, 19.4, 13, 2026),
('signal_qb_mahomes', 'Patrick Mahomes', 'Patrick', 'Mahomes', 'QB', 'KC', 4.5, 4.4, 4.2, 24.1, 11, 2026),
('signal_te_kelce', 'Travis Kelce', 'Travis', 'Kelce', 'TE', 'KC', 4.8, 4.7, 4.9, 17.8, 11, 2026),
('signal_rb_achane', 'De''Von Achane', 'De''Von', 'Achane', 'RB', 'MIA', 5.1, 5.0, 5.2, 18.9, 10, 2026),
('signal_wr_diggs', 'Stefon Diggs', 'Stefon', 'Diggs', 'WR', 'HOU', 5.4, 5.5, 5.8, 17.2, 14, 2026),
('signal_te_laporta', 'Sam LaPorta', 'Sam', 'LaPorta', 'TE', 'DET', 5.7, 5.8, 6.1, 14.6, 5, 2026),
('signal_rb_jacobs', 'Josh Jacobs', 'Josh', 'Jacobs', 'RB', 'GB', 6.0, 5.9, 5.7, 17.8, 5, 2026),
('signal_wr_arstbrown', 'Amon-Ra St. Brown', 'Amon-Ra', 'St. Brown', 'WR', 'DET', 6.2, 6.3, 6.5, 18.1, 5, 2026),
('signal_qb_allen', 'Josh Allen', 'Josh', 'Allen', 'QB', 'BUF', 6.5, 6.3, 6.1, 27.2, 12, 2026),
('signal_rb_pollard', 'Tony Pollard', 'Tony', 'Pollard', 'RB', 'TEN', 7.1, 7.0, 6.8, 15.4, 6, 2026),
('signal_wr_jefferson', 'Justin Jefferson', 'Justin', 'Jefferson', 'WR', 'MIN', 7.3, 7.4, 7.6, 19.8, 13, 2026),
('signal_te_andrews', 'Mark Andrews', 'Mark', 'Andrews', 'TE', 'BAL', 7.5, 7.6, 7.8, 13.1, 14, 2026),
('signal_wr_allen', 'Keenan Allen', 'Keenan', 'Allen', 'WR', 'CHI', 7.8, 7.9, 8.1, 14.2, 7, 2026);

-- Test user (use for local dev only)
-- Note: Create via Supabase auth UI, then this updates their profile
-- update public.users set display_name = 'Test User', subscription_tier = 'pro' where email = 'test@signal.app';
```
