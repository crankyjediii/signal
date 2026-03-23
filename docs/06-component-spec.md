# Signal — Component Specification

**Last Updated:** March 2026  
**Framework:** Next.js 14 + React + Tailwind CSS + TypeScript

All components are in `components/`. Primitives (Button, Badge, etc.) are in `components/ui/`. Feature components are co-located with their feature folder.

---

## Table of Contents

1. [Design Tokens](#1-design-tokens)
2. [UI Primitives](#2-ui-primitives)
3. [Draft Components](#3-draft-components)
4. [Grade Card Components](#4-grade-card-components)
5. [Dashboard Components](#5-dashboard-components)
6. [Chat Components](#6-chat-components)
7. [Tools Components](#7-tools-components)
8. [Layout Components](#8-layout-components)
9. [Paywall & Modal Components](#9-paywall--modal-components)

---

## 1. Design Tokens

Define in `tailwind.config.ts` and CSS variables in `app/globals.css`.

### Colors
```css
:root {
  --bg:          #07090A;
  --bg-2:        #0C1010;
  --bg-3:        #111817;
  --bg-4:        #172020;
  --border:      #1C2A27;
  --border-2:    #243530;
  --muted:       #3D5C52;
  --subtle:      #5E8070;
  --body:        #98B8A8;
  --heading:     #E2EDE8;
  --accent:      #39FF7E;
  --accent-dim:  #25CC60;
  --accent-bg:   #081A10;
  --red:         #FF5050;
  --red-bg:      #180A0A;
  --amber:       #FFB020;
  --amber-bg:    #181000;
  --blue:        #4FA8FF;
  --blue-bg:     #050F1C;
  --purple:      #9B72FF;
}
```

### Typography
```css
--font-display: 'Fraunces', Georgia, serif;    /* Headlines, grade letters */
--font-body:    'Geist', system-ui, sans-serif; /* All body text */
--font-mono:    'IBM Plex Mono', monospace;     /* Data, labels, badges */
```

### Position Colors
| Position | Color |
|---|---|
| QB | `--amber` (#FFB020) |
| RB | `--accent` (#39FF7E) |
| WR | `--blue` (#4FA8FF) |
| TE | `--red` (#FF5050) |
| K  | `--subtle` (#5E8070) |
| DST | `--purple` (#9B72FF) |

---

## 2. UI Primitives

### `Button`
```typescript
// components/ui/Button.tsx
interface ButtonProps {
  variant: 'primary' | 'outline' | 'ghost' | 'danger';
  size: 'xs' | 'sm' | 'md' | 'lg';
  loading?: boolean;
  disabled?: boolean;
  icon?: React.ReactNode;       // Left icon
  iconRight?: React.ReactNode;  // Right icon
  fullWidth?: boolean;
  onClick?: () => void;
  children: React.ReactNode;
}

// Variants:
// primary: bg-accent text-bg, hover: bg-accent/90 -translate-y-px shadow-accent/25
// outline: transparent, border-border-2, hover: bg-bg-3
// ghost:   transparent, no border, hover: bg-bg-3
// danger:  bg-red-bg text-red border-red/20
```

### `Badge`
```typescript
interface BadgeProps {
  variant: 'green' | 'red' | 'amber' | 'blue' | 'ghost' | 'purple';
  size?: 'sm' | 'md';
  children: React.ReactNode;
}
// Always font-mono, uppercase, small text
// Used for: position labels, START/SIT verdicts, ADP tags, tier labels
```

### `Card`
```typescript
interface CardProps {
  accentTop?: boolean;   // Green top border (1 px)
  padding?: 'sm' | 'md' | 'lg';
  className?: string;
  children: React.ReactNode;
}
// Base: bg-bg-2 border-border rounded-xl overflow-hidden
// accentTop adds: border-t-2 border-accent
```

### `Input`
```typescript
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  error?: string;
  icon?: React.ReactNode;
}
// Base: bg-bg-2 border border-border rounded-md px-3 py-2 text-heading
// Focus: border-border-2 ring-2 ring-accent/10
// Error: border-red ring-2 ring-red/10
```

### `Select`
```typescript
interface SelectProps {
  options: Array<{ value: string; label: string }>;
  value: string;
  onChange: (value: string) => void;
  label?: string;
  error?: string;
}
// Custom styled select — not native
// Chevron icon from lucide-react
```

### `Slider`
```typescript
interface SliderProps {
  min: number;
  max: number;
  step?: number;
  value: number;
  onChange: (value: number) => void;
  label?: string;
  showValue?: boolean;
  valueFormat?: (v: number) => string;
}
// accent-color: var(--accent) for thumb and track fill
```

### `Toast`
```typescript
// Uses sonner or react-hot-toast
// Variants: success, error, warning, info
// Position: bottom-right
// Duration: 4s default
toast.success('Draft saved!');
toast.error('AI unavailable — try again');
```

### `PositionBadge`
```typescript
interface PositionBadgeProps {
  position: 'QB' | 'RB' | 'WR' | 'TE' | 'K' | 'DST';
  size?: 'sm' | 'md';
}
// Font-mono, bold, colored by position (see Design Tokens)
// sm: text-[10px] w-[20px]
// md: text-[11px] w-[24px]
```

---

## 3. Draft Components

### `DraftBoard`
Main draft page container.
```typescript
// components/draft/DraftBoard.tsx
interface DraftBoardProps {
  sessionId: string;
  leagueConfig: LeagueConfig;
  initialPlayers: Player[];
  tone: Tone;
  isPro: boolean;
}
// Layout: flex flex-col h-[calc(100vh-50px)]
// Contains: DraftBar + split(PlayerList | AIPanel)
// State: Zustand draftStore
```

### `DraftBar`
Top bar with pick counter and tone toggle.
```typescript
interface DraftBarProps {
  currentRound: number;
  currentPick: number;
  leagueSize: number;
  isUserTurn: boolean;
  tone: Tone;
  onToneChange: (tone: Tone) => void;
}
// Height: 46px fixed
// Left: Logo, pick counter
// Center: "YOUR PICK!" badge (animated, only when isUserTurn)
// Right: ToneToggle
```

### `ToneToggle`
```typescript
interface ToneToglgeProps {
  value: Tone;
  onChange: (tone: Tone) => void;
}
// 3-segment pill toggle: Punchy | Analyst | Convo
// Active segment: bg-bg-4 text-accent
// Inactive: text-muted hover:text-body
```

### `PlayerList`
Left panel — scrollable ADP-sorted player list.
```typescript
interface PlayerListProps {
  players: Player[];
  draftedIds: Set<string>;
  myPickIds: Set<string>;
  onMarkDrafted: (playerId: string) => void;
  searchQuery: string;
  onSearchChange: (q: string) => void;
  positionFilter: PositionFilter;
  onPositionFilterChange: (pos: PositionFilter) => void;
}
// Header: SearchInput + PositionFilterTabs
// Column headers: ADP | POS | Player | Proj | Bye | (action)
// Virtualised list (react-window) for performance
```

### `PlayerRow`
Single player row in the draft list.
```typescript
interface PlayerRowProps {
  player: Player;
  isDrafted: boolean;
  isMyPick: boolean;
  onMarkDrafted: () => void;
}
// Variants:
// default:   normal row
// drafted:   opacity-30 name line-through
// my-pick:   border-l-2 border-accent bg-accent/5
// Hover:     bg-bg-3
// Columns: rank | position | name+team | projected | bye | action-button
// Action: "Other pick" button → small, font-mono, ghost style
// Injury badge: inline after name — "Q" amber, "O"/"D" red
```

### `PositionFilterTabs`
```typescript
interface PositionFilterTabsProps {
  value: PositionFilter;
  onChange: (pos: PositionFilter) => void;
}
// Pills: ALL | QB | RB | WR | TE | K | DST
// Active: bg-bg-3 text-accent
// Inactive: text-muted
```

### `AIPanel`
Right panel — AI recommendations + roster.
```typescript
interface AIPanelProps {
  picks: AIPick[] | null;
  isLoading: boolean;
  round: number;
  pick: number;
  positionNeeds: PositionNeeds;
  roster: RosterSlot[];
  onDraftPick: (playerId: string) => void;
  onUndo: () => void;
  isPro: boolean;
}
// Layout: flex flex-col
// Sections: AIHeader | NeedBar | AIRecs (scrollable) | RosterMini | Footer(buttons)
```

### `AIRecommendationCard`
Single pick recommendation.
```typescript
interface AIRecommendationCardProps {
  pick: AIPick;
  rank: number;
  isTop: boolean;  // Shows "TOP" ribbon
  isSelected: boolean;
  onSelect: () => void;
}
// isTop: border-accent/25 bg-accent/3, "TOP" ribbon (green pill, top-right)
// Selected: border-accent/50
// Contents: rank | position | name | adp-tag | reasoning text
// ADPTag variants: steal(green) | value(blue) | reach(red)
```

### `NeedBar`
Position need indicators.
```typescript
interface NeedBarProps {
  needs: PositionNeeds;
}
// Shows unfilled position slots with priority color:
// high (2+ needed): accent
// mid (1 needed): blue  
// low (0 needed): muted/hidden
```

### `RosterMiniTracker`
Compact roster slots shown in AI panel.
```typescript
interface RosterMiniTrackerProps {
  slots: Array<{ slot: string; position: string; player: Player | null }>;
}
// Each row: slot label | player name (or "Empty" italic)
// Position color on slot label
// Max height: 180px, scrollable
```

---

## 4. Grade Card Components

### `GradeCard`
The shareable grade card container.
```typescript
interface GradeCardProps {
  grade: LetterGrade;
  verdict: string;
  projectedPts: number;
  strengths: string[];
  weaknesses: string[];
  waiverTargets: WaiverTarget[];
  positionGrades: Record<string, LetterGrade>;
  draftContext: string;  // e.g. "12-team PPR · Pick 3 · Aug 2026"
  isPro: boolean;
  id?: string;           // For html2canvas targeting
}
// isPro false: blurs/hides sections below grade + verdict
// Top green line gradient
// Sections: Top(logo+context) | Grade | Roster | Strengths | Weaknesses | Comparison | Footer
```

### `GradeLetter`
The big animated letter.
```typescript
interface GradeLetterProps {
  grade: LetterGrade;
  size?: 'sm' | 'lg';
}
// font-display, huge size
// Color: A/A+ = accent, B+/B = blue, C+/C = amber, D = red
// Text shadow glow matching color
// Animate: fade-in + scale on mount
```

### `GradeSelector`
Interactive letter grade picker (demo UI).
```typescript
// Row of grade buttons: A+ A B+ B C+ C D
// Active: accent-colored border + bg
// onClick: emits selected grade
```

### `PositionGradeBar`
Per-position grade bar chart.
```typescript
interface PositionGradeBarProps {
  grades: Record<string, LetterGrade>;
}
// Small horizontal bars per position
// Height proportional to grade (A+ = 100%, D = 15%)
// Labeled with position + grade letter
```

### `ShareCard`
Share/download actions section.
```typescript
interface ShareCardProps {
  gradeCardRef: React.RefObject<HTMLDivElement>;
  shareText: string;  // Pre-filled tweet text
  referralLink: string;
}
// Buttons: Download PNG | Share on X | Copy Link | Invite League
// Download uses html2canvas on gradeCardRef
```

---

## 5. Dashboard Components

### `WeeklyBriefingCard`
AI-generated action items for the week.
```typescript
interface WeeklyBriefingCardProps {
  actionItems: ActionItem[];
  week: number;
  generatedAt: Date;
  isLoading?: boolean;
}
// Top: "⚡ Week N Action Items" + date
// Each item: colored dot (type color) + text
// Type colors: start=accent, sit=red, pickup=amber, watch=blue, trade=purple
// Subtle green top border gradient
```

### `MatchupWidget`
This week's matchup preview.
```typescript
interface MatchupWidgetProps {
  myTeam: TeamSnapshot;
  opponent: TeamSnapshot;
  winProbability: number;  // 0-100
}
// Two columns: my team (left) vs opponent (right)
// Projected scores in display font
// Win probability bar at bottom
```

### `RecordWidget`
Season record + playoff odds.
```typescript
interface RecordWidgetProps {
  wins: number;
  losses: number;
  ptsPerWeek: number;
  rank: number;
  leagueSize: number;
  playoffOdds: number;
}
// Grid of stat tiles
// Playoff odds: labeled progress bar (green fill)
```

### `InjuryTicker`
Injury alerts for user's roster only.
```typescript
interface InjuryTickerProps {
  injuries: InjuryAlert[];  // Filtered to user's players
}
// Header: amber dot + "Injury Alerts — Your Roster"
// Each row: name | position·team·injury-type | status badge
// Status: Q=amber, O=red, D=red, IR=purple
// Empty state: "No injury updates for your players"
```

### `QuickToolsGrid`
4-button grid for fast navigation.
```typescript
interface QuickToolsGridProps {
  onNavigate: (tool: 'chat' | 'start-sit' | 'trade' | 'waivers') => void;
  pendingTrades?: number;
}
// 4 tiles: AI Chat | Start/Sit | Trade | Waivers
// Each: icon + label + sub-label
// Trade tile shows badge if pendingTrades > 0
```

### `AppSidebar`
Left navigation sidebar (desktop).
```typescript
interface AppSidebarProps {
  activeRoute: string;
  league: League | null;
  week: number;
  isPro: boolean;
}
// Logo + league badge + "WEEK N LIVE" indicator
// Nav items: Dashboard | Chat | Start/Sit | Trade | Waivers | Roster | Settings
// Active: bg-bg-4 + accent icon
// Bottom: ProUpgradeCard (free users) or subscription info (pro users)
```

---

## 6. Chat Components

### `ChatShell`
Main chat page container.
```typescript
interface ChatShellProps {
  threads: ChatThread[];
  activeThreadId: string;
  roster: RosterSlot[];
  onSelectThread: (id: string) => void;
  isPro: boolean;
}
// Layout: sidebar(260px) + main
```

### `ChatSidebar`
Thread list + roster context.
```typescript
// Top: Logo + roster list (compact)
// Below: thread list grouped by "This Week" / "Last Week"
// Each thread: title + preview text + timestamp
// Active thread: border-l-2 border-accent bg-bg-4
```

### `ChatMessage`
Single message bubble.
```typescript
interface ChatMessageProps {
  role: 'user' | 'assistant';
  content: string;   // Can contain HTML for bold/links
  isStreaming?: boolean;
}
// user: right-aligned, bg-bg-4, top-right-radius = 4px
// assistant: left-aligned, bg-bg-3, top-left-radius = 4px
// Streaming: shows typing cursor at end of content
```

### `TypingIndicator`
Three-dot animation during AI response.
```typescript
// 3 dots with staggered bounce animation
// Shown while AI is generating
```

### `QuickPrompts`
Suggested prompt buttons above input.
```typescript
interface QuickPromptsProps {
  prompts: string[];
  onSelect: (prompt: string) => void;
}
// Horizontal scrollable row of pill buttons
// Hidden after user sends first message
```

### `ChatInput`
Message input + send button.
```typescript
interface ChatInputProps {
  value: string;
  onChange: (v: string) => void;
  onSend: () => void;
  isLoading?: boolean;
  disabled?: boolean;
}
// Textarea: auto-grow up to 120px, then scroll
// Enter: send, Shift+Enter: newline
// Send button: accent colored, up-arrow icon
// Disabled when isLoading
```

---

## 7. Tools Components

### `TradeBuilder`
Input section for trade analyzer.
```typescript
interface TradeBuilderProps {
  myRoster: Player[];
  onGivingChange: (players: Player[]) => void;
  onReceivingChange: (players: Player[]) => void;
  onAnalyze: () => void;
  isLoading: boolean;
}
// 3-column layout: giving | vs-divider | receiving
// Each side: PlayerChip list + "Add player" autocomplete
// Analyze button at bottom
```

### `TradeVerdict`
Trade analysis result.
```typescript
interface TradeVerdictProps {
  verdict: 'ACCEPT' | 'DECLINE' | 'COUNTER';
  summary: string;
  reasoning: string;
  giveValue: number;
  receiveValue: number;
  counterSuggestion?: string;
  valueBreakdown: ValueBreakdown;
}
// Verdict text: big font-display, colored (accept=accent, decline=red, counter=amber)
// Value bars: side-by-side comparison
// Counter suggestion card: amber background
```

### `StartSitCard`
Single player start/sit analysis.
```typescript
interface StartSitCardProps {
  player: Player;
  verdict: 'START' | 'SIT' | 'WATCH';
  matchup: string;
  reasoning: string;
  projectedPts: number;
}
// Border-left accent by verdict color
// Verdict badge top-right
// Projected pts: font-display, bottom-right
// Click to expand full reasoning
```

### `WaiverCard`
Single waiver wire recommendation.
```typescript
interface WaiverCardProps {
  rank: number;
  player: Player;
  availabilityPct: number;
  projectedPts: number;
  reasoning: string;
  streamOrHold: 'stream' | 'hold';
  dropSuggestion: string;
  tags: string[];
  onAdd: () => void;
}
// rank: large font-display, accent if rank === 1
// right column: projected pts + "+ Add" button
// Drop suggestion: small red card at bottom
```

---

## 8. Layout Components

### `AppNav` (Top navigation bar)
```typescript
interface AppNavProps {
  user: User | null;
  isPro: boolean;
}
// Fixed top, height 50px, backdrop blur
// Left: Logo (click → home)
// Center: Nav links (scrollable on mobile)
// Right: Pro badge or "Upgrade" button + avatar
```

### `PageContainer`
```typescript
interface PageContainerProps {
  children: React.ReactNode;
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full';
  padding?: boolean;
}
// Handles padding-top: 50px for nav
// Centers content with max-width
```

### `SectionHeader`
```typescript
interface SectionHeaderProps {
  eyebrow?: string;   // Small mono label above title
  title: string;
  description?: string;
}
// eyebrow: font-mono text-accent uppercase tracking-wider
//          with green 20px line before it
// title: font-display
// description: text-subtle
```

### `Divider`
```typescript
// <hr> styled as: border-0 border-t border-border my-14
```

---

## 9. Paywall & Modal Components

### `UpgradeModal`
```typescript
interface UpgradeModalProps {
  isOpen: boolean;
  onClose: () => void;
  trigger: 'draft-round-6' | 'start-sit-limit' | 'trade-limit' | 'pro-feature' | 'grade-card';
  featureName?: string;
}
// trigger determines the copy shown
// Always shows both pricing options: $7.99/mo + $39.99/season
// Primary CTA: opens Stripe checkout
// Secondary: dismiss
// Non-dismissible for draft-round-6 (must choose upgrade or end draft)
```

### `ProFeatureGate`
Wrapper that blurs content and shows upgrade prompt.
```typescript
interface ProFeatureGateProps {
  isLocked: boolean;
  featureName: string;
  description: string;
  children: React.ReactNode;
}
// isLocked: wraps children in relative div with blur + overlay
// Overlay: feature name + description + upgrade button
// isUnlocked: renders children normally
```

### `ConfirmModal`
Generic confirmation dialog.
```typescript
interface ConfirmModalProps {
  isOpen: boolean;
  title: string;
  body: string;
  confirmLabel: string;
  confirmVariant?: 'primary' | 'danger';
  onConfirm: () => void;
  onCancel: () => void;
}
```

### `PaywallBanner`
Inline banner for feature teasers (not full modal).
```typescript
interface PaywallBannerProps {
  message: string;
  ctaLabel: string;
  onCta: () => void;
}
// Compact horizontal bar with message + CTA button
// bg-accent-bg border-accent/20
// Used in: chat (above input for free users), waiver wire header
```
