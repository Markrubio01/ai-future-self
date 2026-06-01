# Design Document

## Overview

Future Self AI is built inside the existing Next.js application at `future-self-ai/` (Next.js 16 App Router, React 19, TypeScript, Tailwind CSS v4). The application is a single authenticated app shell that wraps feature areas (Dashboard, Chat, Goals, Routines, Journal, Progress, Insights, Notifications, Future Self Profile, Settings), preceded by a public marketing/auth surface and a focused onboarding wizard.

The defining capability is the **Future Self**: a Google Gemini-powered conversational agent that speaks to the user in the first person as a warm, emotionally aware version of their future self (or a chosen relationship archetype). Its quality comes from a layered memory and persona system that assembles personalized context for every generation call, rather than from raw model prompting alone.

This document specifies how to implement the functional and non-functional requirements in `requirements.md`. The UI is governed by the `stitch_future_self_vision/` design source (DESIGN.md plus per-screen `code.html`/`screen.png`); this document translates those tokens and layouts into a concrete Tailwind v4 + Shadcn UI implementation and defines the data models, AI subsystems, API surface, and correctness properties needed to build the product.

### Key Design Decisions

- **Single existing app, no duplication.** All work happens inside `future-self-ai/`. No second Next.js project is created.
- **Route groups separate three surfaces.** `(marketing)` for public pages, `(auth)` for login/register, `(onboarding)` for the wizard, and `(app)` for the authenticated shell. Only `(app)` renders the Navigation_Shell; `(onboarding)` deliberately suppresses it.
- **Server-first data access.** Reads happen in Server Components / server-side query functions; writes happen through Server Actions (forms, mutations) and a small number of Route Handlers (streaming chat, OAuth/NextAuth, webhooks). Every data access path enforces user scoping.
- **Defense in depth for auth.** `proxy.ts` (Next.js 16's renamed middleware) performs optimistic redirects for unauthenticated/onboarding-incomplete users; the authoritative checks live in a server-side `requireUser()` data-access layer that scopes every query by `userId`.
- **AI as composable engines.** The Future_Self_Engine, Persona_Engine, Memory_System, Personality_Engine, Recommendation_Engine, Reflection_Engine, and Notification_Engine are separate server-side modules with pure, testable cores and thin Gemini/IO adapters. This makes the high-value logic (context assembly, retrieval ranking, response-rule enforcement, trait derivation) unit- and property-testable without calling the model.
- **Persistence.** PostgreSQL via Prisma. AWS S3 stores user-uploaded avatars and exported data archives. Deployment targets AWS.

### Technology Stack

| Concern | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS v4 (CSS-first `@theme`), Shadcn UI, Lucide React |
| Animation | Framer Motion |
| Forms / validation | React Hook Form + Zod (shared schemas client + server) |
| Client data cache | TanStack Query (client islands: chat, optimistic toggles) |
| Server mutations | Server Actions + Route Handlers |
| Auth | NextAuth (Credentials + Google OAuth), database sessions via Prisma adapter |
| Database | PostgreSQL + Prisma ORM |
| Object storage | AWS S3 (avatars, data exports) |
| LLM | Google Gemini (`@google/genai`) |
| Deployment | AWS |

> **Note on Lucide vs Material Symbols:** the design source `code.html` files use Google Material Symbols. DESIGN.md and the confirmed stack specify **Lucide React**. Lucide is the implementation target; each Material Symbol is mapped to its closest Lucide equivalent (see Components and Interfaces → Icon Mapping).

## Architecture

### High-Level Architecture

```mermaid
graph TD
    subgraph Client["Browser (React 19)"]
        Shell["Navigation Shell + Feature Pages"]
        ChatUI["Chat Island (TanStack Query + stream reader)"]
        Forms["RHF + Zod Forms"]
    end

    subgraph Edge["proxy.ts (optimistic auth/onboarding redirects)"]
    end

    subgraph Server["Next.js Server (App Router)"]
        RSC["Server Components / Pages"]
        SA["Server Actions"]
        RH["Route Handlers (/api/*)"]
        DAL["Data Access Layer (requireUser + scoped queries)"]
        subgraph Engines["AI Engines"]
            FSE["Future Self Engine"]
            PERS["Persona Engine"]
            MEM["Memory System"]
            PE["Personality Engine"]
            REC["Recommendation Engine"]
            REF["Reflection Engine"]
            NOTE["Notification Engine"]
        end
    end

    subgraph External["External Services"]
        DB[("PostgreSQL via Prisma")]
        S3[("AWS S3")]
        GEM["Google Gemini"]
        GOOG["Google OAuth"]
    end

    Shell --> Edge --> RSC
    ChatUI --> RH
    Forms --> SA
    RSC --> DAL
    SA --> DAL
    RH --> DAL
    SA --> Engines
    RH --> Engines
    Engines --> MEM
    MEM --> DAL
    DAL --> DB
    Engines --> GEM
    DAL --> S3
    RH --> GOOG
```

### Request and Data Flow

1. **Navigation request** hits `proxy.ts`, which reads the session cookie and performs *optimistic* redirects: unauthenticated users requesting a protected path go to `/login`; authenticated users with `onboardingCompletedAt == null` requesting any `(app)` route are sent to `/setup`; authenticated users requesting `/`, `/login`, or `/register` are sent to `/dashboard`.
2. **Server Component render** calls the Data Access Layer (DAL). `requireUser()` resolves the authoritative session server-side and throws an `AuthError` if absent; every query function takes the resolved `userId` and filters on it.
3. **Mutations** (create goal, toggle routine, save journal, advance onboarding step, update settings) run as Server Actions. Each action: resolves `requireUser()`, validates input with a shared Zod schema, performs a scoped Prisma write, optionally records a memory, and calls `revalidatePath`/`revalidateTag`.
4. **Chat** posts to a Route Handler that streams the Gemini response. The handler assembles context via the Memory_System + Persona_Engine, applies response rules, persists both user and Future_Self turns as `Conversation` memories, and streams tokens back to the chat island.
5. **Background/derived work** (trait updates, reflections, notification generation) runs through engine functions invoked from actions or scheduled jobs (see Notification Engine).

### Route Structure (App Router)

```
future-self-ai/
  app/
    layout.tsx                      # root: fonts (Geist + Inter), <html>, providers
    globals.css                     # Tailwind v4 @theme tokens
    (marketing)/
      page.tsx                      # "/" landing (redirects to /dashboard if authed)
    (auth)/
      login/page.tsx                # "/login"
      register/page.tsx             # "/register"
    (onboarding)/
      setup/
        layout.tsx                  # NO Navigation_Shell (suppressed)
        page.tsx                    # wizard host (step routing + draft state)
    (app)/
      layout.tsx                    # Navigation_Shell (side nav, bottom nav, top bar, FAB)
      dashboard/page.tsx            # "/dashboard"
      chat/page.tsx                 # "/chat"
      goals/page.tsx                # "/goals"
      goals/[id]/page.tsx           # "/goals/[id]"
      routines/page.tsx             # "/routines"
      journal/page.tsx              # "/journal"
      progress/page.tsx             # "/progress"
      insights/page.tsx             # "/insights"
      notifications/page.tsx        # "/notifications"
      future-self/page.tsx          # "/future-self" (persona profile)
      settings/page.tsx             # "/settings" (Profile/Appearance/Privacy/AI Personality tabs)
    api/
      auth/[...nextauth]/route.ts   # NextAuth handler (Credentials + Google)
      chat/route.ts                 # POST streaming chat
      generation/route.ts           # POST onboarding -> persona generation (optionally streamed)
      export/route.ts               # GET privacy data export (.json)
  proxy.ts                          # optimistic auth + onboarding redirects
  lib/
    auth/                           # NextAuth config, session helpers, requireUser
    db/                             # Prisma client singleton, scoped query functions (DAL)
    ai/                             # engines (future-self, persona, memory, personality, recommendation, reflection, notification)
    validation/                     # shared Zod schemas
    s3/                             # S3 client + signed URL helpers
  components/                       # Shadcn UI + app components (nav shell, cards, wizard steps)
  prisma/schema.prisma
```

### Screen-to-Route Mapping

| Design source folder | Route | Route group | Shell |
| --- | --- | --- | --- |
| (landing, per DESIGN.md brand) | `/` | `(marketing)` | none |
| `login_future_self_ai` | `/login` | `(auth)` | none |
| `register_future_self_ai` | `/register` | `(auth)` | none |
| `setup_who_we_are_*` | `/setup` step 1 (Identity & Self-Perception) | `(onboarding)` | suppressed |
| `setup_handling_life_*` | `/setup` step 2 (Life-Handling) | `(onboarding)` | suppressed |
| `setup_motivation_*` | `/setup` step 3 (Motivation) | `(onboarding)` | suppressed |
| `setup_care_*` | `/setup` step 4 (Care & Understanding) | `(onboarding)` | suppressed |
| `setup_story_*` | `/setup` step 5 (Story) | `(onboarding)` | suppressed |
| `setup_future_vision_*` | `/setup` step 6 (Future Vision & Persona) | `(onboarding)` | suppressed |
| `setup_generation_*` | `/setup` generation state | `(onboarding)` | suppressed |
| `dashboard_future_self_ai` | `/dashboard` | `(app)` | full |
| `future_self_chat_*` | `/chat` | `(app)` | full (FAB hidden on chat) |
| `goals_future_self_ai` | `/goals` | `(app)` | full |
| `goal_details_future_self_ai` | `/goals/[id]` | `(app)` | full |
| `routines_future_self_ai` | `/routines` | `(app)` | full |
| `journal_future_self_ai` | `/journal` | `(app)` | full |
| `progress_future_self_ai` | `/progress` | `(app)` | full |
| `insights_future_self_ai` | `/insights` | `(app)` | full |
| `notifications_future_self_ai` | `/notifications` | `(app)` | full |
| `future_self_profile_*` | `/future-self` | `(app)` | full |
| `settings_future_self_ai`, `settings_privacy_*` | `/settings` | `(app)` | full |

> **Onboarding step model:** the design source labels steps inconsistently (one screen shows "Step 1 of 4", others "Step 3 of 5" or "Step 6 of 6"). The requirements (R5.1, R6-R11) define **six content steps** plus a terminal generation state. The implementation uses **6 steps** and renders the progress indicator as "Step N of 6". This is an intentional reconciliation of the design source against the authoritative requirements.

### Design System Mapping (DESIGN.md → Tailwind v4 + Shadcn)

Tailwind v4 uses a CSS-first config via `@theme` in `globals.css` (no `tailwind.config.js` color block). The DESIGN.md tokens and the per-screen `tailwind.config` blocks are translated as follows.

```css
/* app/globals.css */
@import "tailwindcss";

@theme {
  /* Brand / surface palette (DESIGN.md) */
  --color-surface: #f8f9ff;
  --color-surface-dim: #cbdbf5;
  --color-surface-container-lowest: #ffffff;
  --color-surface-container-low: #eff4ff;
  --color-surface-container: #e5eeff;
  --color-surface-container-high: #dce9ff;
  --color-surface-container-highest: #d3e4fe;
  --color-on-surface: #0b1c30;
  --color-on-surface-variant: #464554;
  --color-outline: #767586;
  --color-outline-variant: #c7c4d7;
  --color-inverse-surface: #213145;

  --color-primary: #4648d4;            /* Visionary Indigo */
  --color-on-primary: #ffffff;
  --color-primary-container: #6063ee;
  --color-on-primary-container: #fffbff;
  --color-secondary: #a93349;          /* Soft Rose */
  --color-on-secondary: #ffffff;
  --color-secondary-container: #fe7488;
  --color-secondary-fixed: #ffdadc;
  --color-tertiary: #6b38d4;
  --color-tertiary-container: #8455ef;
  --color-error: #ba1a1a;
  --color-error-container: #ffdad6;
  --color-on-error: #ffffff;

  /* Typography: Geist (display/headline/label), Inter (body) */
  --font-display: var(--font-geist);
  --font-heading: var(--font-geist);
  --font-label: var(--font-geist);
  --font-body: var(--font-inter);

  /* Radii (DESIGN.md "large friendly radii") */
  --radius-sm: 0.25rem;
  --radius: 0.5rem;
  --radius-md: 0.75rem;
  --radius-lg: 1rem;     /* buttons/inputs default */
  --radius-xl: 1.5rem;   /* cards/sections */

  /* Spacing scale (4/8/16/24/48/80) */
  --spacing-base: 4px;
  --spacing-xs: 8px;
  --spacing-sm: 16px;
  --spacing-md: 24px;
  --spacing-lg: 48px;
  --spacing-xl: 80px;
}
```

Supporting design utilities (defined once and reused across screens):

- **`.glass-panel`** - `background: rgba(255,255,255,0.8); backdrop-filter: blur(20px); border: 1px solid var(--color-outline-variant)`. This is the Level 2 "Glass" elevation used by nav bars, cards, and floating panels in every screen.
- **Gradient brand fill** - `linear-gradient(135deg, #4648d4 0%, #a93349 100%)` used for primary buttons, the FAB, progress fills, and `gradient-text` headings.
- **Type scale** - utility classes / Shadcn variants mapping `display-lg` (48/56), `headline-lg` (32/40), `headline-md` (24/32), `body-lg` (18/28), `body-md` (16/24), `label-md` (14/20), `label-sm` (12/16).

**Fonts** are loaded with `next/font/google` in the root layout: `Geist` exposed as `--font-geist` and `Inter` as `--font-inter`. (The current `layout.tsx` already wires Geist; Inter is added and `Geist_Mono` dropped unless needed.)

**Shadcn UI** is initialized with the indigo primary and the radii above; the component registry (`Button`, `Input`, `Textarea`, `Card`, `Dialog`, `Tabs`, `Slider`, `Checkbox`, `RadioGroup`, `Progress`, `Badge`, `Avatar`, `Sonner` toasts, `DropdownMenu`, `Select`) is themed to the glass aesthetic. Theme switching (Light/Dark/System) uses `next-themes`, with the dark palette derived from DESIGN.md's "Deep Navy" guidance and the per-screen `.dark` glass overrides.

## Components and Interfaces

### Navigation Shell

The Navigation_Shell is implemented as the `(app)/layout.tsx` and a set of components. It is the consistent frame for all authenticated feature routes and is **never** rendered for `(marketing)`, `(auth)`, or `(onboarding)`.

```mermaid
graph LR
    AppLayout["(app)/layout.tsx"] --> SideNav["SideNav (desktop, md+, w-64 fixed, glass)"]
    AppLayout --> TopBar["TopAppBar (sticky, title + notifications + avatar)"]
    AppLayout --> Content["Page content (ml-64 on md+)"]
    AppLayout --> BottomNav["BottomNav (mobile only, glass, 5 tabs)"]
    AppLayout --> FAB["FloatingChatButton (gradient, bottom-right)"]
```

- **SideNav** (desktop, `hidden md:flex`, `w-64`, fixed, glass): brand mark, primary items (Dashboard, Chat, Goals, Routines, Journal, Progress, Insights) and a divided footer group (Profile, Settings). Active item uses `text-primary`, `border-r-4 border-primary`, filled icon.
- **TopAppBar** (sticky, `h-16`, glass, offset `md:ml-64`): page title, notifications bell (links `/notifications`, unread dot), avatar menu (Profile, Settings, Sign out).
- **BottomNav** (`md:hidden`, glass, rounded top): Home, Chat, Goals, Journal, Insights (the 5 primary mobile tabs per design source).
- **FloatingChatButton** (gradient circle, `bottom-24 right-6` mobile / `bottom-10 right-10` desktop): navigates to `/chat`; hidden when already on `/chat`.
- **Active-state resolution** uses `usePathname()` in a thin client component; the rest of the shell stays a Server Component.

**Onboarding suppression (R5.6):** because `(onboarding)/setup/layout.tsx` is a sibling of `(app)/layout.tsx` and not nested within it, the shell components are structurally absent during onboarding. The generation state and all six steps render on a focused full-bleed canvas with only a minimal top bar.

### Icon Mapping (Material Symbols → Lucide)

| Material Symbol (design source) | Lucide React |
| --- | --- |
| `dashboard` | `LayoutDashboard` |
| `chat` | `MessageCircle` |
| `emoji_events` | `Trophy` |
| `event_repeat` | `Repeat` |
| `menu_book` | `BookOpen` |
| `query_stats` | `BarChart3` |
| `auto_awesome` | `Sparkles` |
| `person` / `account_circle` | `User` / `CircleUser` |
| `settings` | `Settings` |
| `notifications` | `Bell` |
| `local_fire_department` | `Flame` |
| `rocket_launch` | `Rocket` |
| `add` / `add_circle` | `Plus` / `PlusCircle` |
| `more_vert` / `more_horiz` | `MoreVertical` / `MoreHorizontal` |
| `mic` | `Mic` |
| `send` | `Send` |

### Feature Components (per screen)

- **Dashboard** (`/dashboard`): bento grid of glass panels - hero welcome + daily completion ring, Active Goals progress list, Today's Routines checklist (optimistic toggle), Future Self message card, Streak card, Mood check-in, Recent Journal snippet, Upcoming Milestones, Vision Board. Server Component fetches a `DashboardSummary`; the routine checklist and mood check-in are client islands using Server Actions.
- **Chat** (`/chat`): header (Future_Self avatar + archetype name + online status), scrollable message list (user vs Future_Self bubbles, timestamps), typing indicator, quick-reply chips, glass input console with mic + send. Client island reads a streamed response from `/api/chat`.
- **Goals** (`/goals`): "Mission Board" - search input, category + priority + sort filters, responsive card grid. Cards show category and priority badges, title, description, progress bar, deadline, status; a `MoreVertical` menu offers Edit/Archive/Delete. "Create Goal" opens a Dialog with an RHF+Zod form.
- **Goal Details** (`/goals/[id]`): hero card (category, title, description, deadline, total progress, days remaining, consistency), Milestones checklist (add/check/reorder via Server Actions), Future_Self advice card, a clarity chart, connected routines, and a journey timeline.
- **Routines** (`/routines`): list/calendar toggle, category filter chips, routine cards (icon, title, description, frequency, reminder time, status pill, completion rate bar), AI Visionary Insight panel with "Optimize Routine", "Create Routine" Dialog.
- **Journal** (`/journal`): mood selector (emoji set), three reflection prompts ("What went well?", "What was difficult?", "What will you improve?"), Save Draft / Submit Reflection actions, recent-entries sidebar, AI insight widget.
- **Progress** (`/progress`): KPI cards (Consistency Score, Completion Rate, Goals Achieved, Current Streak), 90-day consistency heatmap, mood/energy correlation chart, timeframe filters. Rendered from aggregates computed in the DAL.
- **Insights** (`/insights`): reflection header, predictive growth curve (actual vs projected), behavior-discovery cards (e.g., "Morning Prime"). Produced by the Reflection_Engine.
- **Notifications** (`/notifications`): grouped list of notifications/reminders with read/unread state and actions; mark-read via Server Action.
- **Future Self Profile** (`/future-self`): persona summary - archetype name, relationship type, communication style, motivation style, comfort style, core persona insight, derived trait overview, and a regenerate control.
- **Settings** (`/settings`): internal tabs - Profile (name, email, bio, timezone, language, avatar upload to S3), Appearance (theme, accent, text scaling, motion toggle), Privacy (data-sharing/visibility toggles, 2FA, download `.json`, delete account), AI Personality (four tone sliders, Apply Evolution).

### AI Engine Interfaces

All engines live in `lib/ai/` as server-only modules. Cores are pure functions over typed inputs; adapters wrap Gemini and Prisma.

```ts
// lib/ai/types.ts
type MemoryType =
  | 'LONG_TERM' | 'SHORT_TERM' | 'CONVERSATION' | 'GOAL' | 'ROUTINE'
  | 'JOURNAL' | 'MOOD' | 'MOTIVATION' | 'COMFORT' | 'RELATIONSHIP'
  | 'PROGRESS' | 'INSIGHT';

interface MemoryRecord {
  id: string; userId: string; type: MemoryType;
  content: string; salience: number;      // 0..1 importance weight
  createdAt: Date; lastAccessedAt: Date | null;
  sourceType?: string; sourceId?: string; // e.g. 'GOAL' + goalId
}

// Memory System
interface MemorySystem {
  record(userId: string, input: NewMemory): Promise<MemoryRecord>;
  retrieve(userId: string, q: RetrievalQuery): Promise<MemoryRecord[]>; // ranked, scoped
}
interface RetrievalQuery {
  intent: string; types?: MemoryType[]; limit: number; recencyHalfLifeDays?: number;
}

// Persona Engine
interface PersonaEngine {
  resolve(userId: string): Promise<ResolvedPersona>;     // archetype + tone weights + style
  systemDirective(p: ResolvedPersona): string;            // persona portion of the prompt
}

// Future Self Engine
interface FutureSelfEngine {
  assembleContext(userId: string, userMessage: string): Promise<AssembledContext>;
  buildPrompt(ctx: AssembledContext): GeminiPrompt;
  generate(prompt: GeminiPrompt): AsyncIterable<string>;  // streamed tokens
  enforceResponseRules(text: string): string;             // pure, testable
}

// Personality Engine
interface PersonalityEngine {
  derive(responses: OnboardingResponses): TraitProfile;   // pure, testable
  update(current: TraitProfile, signals: BehaviorSignals): TraitProfile; // pure
}

// Recommendation / Reflection / Notification engines
interface RecommendationEngine { suggest(userId: string): Promise<{ goals: GoalSuggestion[]; routines: RoutineSuggestion[] }>; }
interface ReflectionEngine { weekly(userId: string): Promise<ReflectionSummary>; behaviorDiscovery(userId: string): Promise<BehaviorWindow[]>; }
interface NotificationEngine { generate(userId: string, now: Date): Promise<NotificationDraft[]>; }
```

### API Surface

| Path / Action | Type | Auth | Purpose |
| --- | --- | --- | --- |
| `/api/auth/[...nextauth]` | Route Handler | public | NextAuth (Credentials + Google), session issue/destroy |
| `/api/chat` | Route Handler (POST, stream) | required | Stream Future_Self reply; persist conversation memories |
| `/api/generation` | Route Handler (POST) | required | Generate persona + suggestions from onboarding responses |
| `/api/export` | Route Handler (GET) | required | Stream a user-scoped `.json` data archive |
| `registerUser` | Server Action | public | Validate + create user (hashed password) |
| `saveOnboardingStep` | Server Action | required | Persist a step's responses (draft) |
| `completeOnboarding` | Server Action | required | Finalize persona, set `onboardingCompletedAt`, redirect |
| `createGoal` / `updateGoal` / `archiveGoal` / `deleteGoal` | Server Action | required | Goal CRUD (scoped) |
| `addMilestone` / `toggleMilestone` | Server Action | required | Milestone management; recompute goal progress |
| `createRoutine` / `updateRoutine` / `toggleRoutineCompletion` | Server Action | required | Routine management + completion history |
| `saveJournalDraft` / `submitJournalEntry` | Server Action | required | Journal persistence; submit triggers AI analysis |
| `setMood` | Server Action | required | Record a mood check-in |
| `updateProfile` / `updateAppearance` / `updatePrivacy` / `updateToneWeights` | Server Action | required | Settings sections |
| `markNotificationRead` | Server Action | required | Notification state |

### Authentication and Session Protection

- **NextAuth** with the Prisma adapter and **database sessions**. Providers: Credentials (email + bcrypt/argon2-hashed password) and Google OAuth. "Remember Me" (R3.4) extends the session `maxAge` when selected at login.
- **`proxy.ts`** (optimistic, per Next.js 16 guidance that proxy is not a full authorization layer): reads the session token; redirects unauthenticated users away from protected paths to `/login`; redirects authenticated-but-onboarding-incomplete users to `/setup` for any `(app)` route; redirects authenticated users away from `/`, `/login`, `/register` to `/dashboard`.
- **`requireUser()` DAL** (authoritative): resolves the session on the server, throws `AuthError` when missing, and returns the `userId`. Every query/mutation function accepts that `userId` and filters on it (R4.2, R4.4). Cross-user resource access yields a `ForbiddenError` mapped to an authorization error response (R4.5).
- **Sign out** destroys the session and redirects to `/login` (R4.3).

## Data Models

The schema is implemented with Prisma against PostgreSQL. Every user-owned model carries a `userId` foreign key with `onDelete: Cascade`, and is always queried through the scoped DAL.

```prisma
// prisma/schema.prisma (illustrative)

model User {
  id                  String    @id @default(cuid())
  legalName           String
  preferredName       String?
  email               String    @unique
  passwordHash        String?                 // null for OAuth-only accounts
  image               String?                 // S3 key/URL
  bio                 String?
  timezone            String    @default("UTC")
  language            String    @default("en")
  onboardingCompletedAt DateTime?             // null => onboarding incomplete (R4.6)
  createdAt           DateTime  @default(now())
  updatedAt           DateTime  @updatedAt

  accounts        Account[]                   // NextAuth
  sessions        Session[]                   // NextAuth
  persona         Persona?
  traitProfile    TraitProfile?
  onboardingDraft OnboardingDraft?
  goals           Goal[]
  routines        Routine[]
  journalEntries  JournalEntry[]
  moods           Mood[]
  memories        Memory[]
  notifications   Notification[]
  appearance      AppearanceSettings?
  privacy         PrivacySettings?
}

model Persona {
  id                 String   @id @default(cuid())
  userId             String   @unique
  user               User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  archetypeName      String                    // e.g. "The Balanced Visionary"
  relationshipType   RelationshipType
  communicationStyle CommunicationStyle
  motivationStyle    String
  comfortStyle       String
  corePersonaInsight String
  neverForget        String?                   // R11.2
  // Tone weights (1..100), R "AI Personality" sliders + Tone_Weight glossary
  toneSupportiveTough   Int @default(50)
  toneFunnySerious      Int @default(50)
  toneShortDetailed     Int @default(50)
  toneRelaxedDisciplined Int @default(50)
  createdAt          DateTime @default(now())
  updatedAt          DateTime @updatedAt
}

enum RelationshipType { FUTURE_YOU BEST_FRIEND OLDER_BROTHER OLDER_SISTER MENTOR COACH }
enum CommunicationStyle { GENTLE_SUPPORTIVE DIRECT_CHALLENGING TOUGH_LOVE }

model TraitProfile {
  id            String   @id @default(cuid())
  userId        String   @unique
  user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  // 13 derived traits (R13.1) stored as structured values
  socialEnergy           Int   // 0..100 inferred
  confidence             Int
  emotionalSensitivity   Int
  stressResponse         String
  motivationStyle        String
  comfortStyle           String
  disciplineLevel        Int
  consistencyLevel       Int
  communicationPreference String
  relationshipPreference RelationshipType
  rewardPreference       String
  burnoutIndicators      String[]              // multi-select
  recoveryMethods        String[]              // multi-select
  derivedFromVersion     Int   @default(1)     // bumped on update (R13.4)
  updatedAt              DateTime @updatedAt
}

model OnboardingDraft {
  id          String   @id @default(cuid())
  userId      String   @unique
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  currentStep Int      @default(1)             // 1..6
  responses   Json                             // partial per-step responses (R5.3, R5.5)
  updatedAt   DateTime @updatedAt
}

model Goal {
  id          String      @id @default(cuid())
  userId      String
  user        User        @relation(fields: [userId], references: [id], onDelete: Cascade)
  title       String
  description String?
  category    String
  priority    GoalPriority @default(MEDIUM)
  deadline    DateTime?
  status      GoalStatus   @default(ACTIVE)
  progress    Int          @default(0)          // 0..100, derived from milestones
  createdAt   DateTime     @default(now())
  updatedAt   DateTime     @updatedAt
  milestones  Milestone[]
  @@index([userId])
}

enum GoalPriority { LOW MEDIUM HIGH }
enum GoalStatus { ACTIVE COMPLETED ARCHIVED }

model Milestone {
  id          String   @id @default(cuid())
  goalId      String
  goal        Goal     @relation(fields: [goalId], references: [id], onDelete: Cascade)
  title       String
  completed   Boolean  @default(false)
  completedAt DateTime?
  dueDate     DateTime?
  order       Int      @default(0)
  @@index([goalId])
}

model Routine {
  id           String   @id @default(cuid())
  userId       String
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  title        String
  description  String?
  frequency    String                           // DAILY, WEEKDAYS, "3x Weekly", etc.
  reminderTime String?                          // "07:00"
  category     String?
  status       RoutineStatus @default(ACTIVE)
  createdAt    DateTime @default(now())
  completions  RoutineCompletion[]
  @@index([userId])
}

enum RoutineStatus { ACTIVE PAUSED }

model RoutineCompletion {
  id         String   @id @default(cuid())
  routineId  String
  routine    Routine  @relation(fields: [routineId], references: [id], onDelete: Cascade)
  date       DateTime                            // day of completion (date-only semantics)
  completed  Boolean  @default(true)
  @@unique([routineId, date])                    // idempotent per day
  @@index([routineId])
}

model JournalEntry {
  id          String   @id @default(cuid())
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  mood        MoodLevel?
  wentWell    String?
  difficult   String?
  improve     String?
  isDraft     Boolean  @default(true)            // Save Draft vs Submit
  entryDate   DateTime @default(now())
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  @@index([userId, entryDate])
}

enum MoodLevel { RADIANT OPTIMISTIC NEUTRAL REFLECTIVE TIRED CHALLENGED }

model Mood {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  level     MoodLevel
  recordedAt DateTime @default(now())
  source    String                               // "dashboard" | "journal"
  @@index([userId, recordedAt])
}

model Memory {
  id             String     @id @default(cuid())
  userId         String
  user           User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  type           MemoryType
  content        String
  salience       Float      @default(0.5)         // 0..1
  sourceType     String?
  sourceId       String?
  createdAt      DateTime   @default(now())
  lastAccessedAt DateTime?
  @@index([userId, type])
  @@index([userId, createdAt])
}

enum MemoryType {
  LONG_TERM SHORT_TERM CONVERSATION GOAL ROUTINE JOURNAL
  MOOD MOTIVATION COMFORT RELATIONSHIP PROGRESS INSIGHT
}

model Notification {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  title     String
  body      String
  category  String                                // reminder | insight | system
  read      Boolean  @default(false)
  scheduledFor DateTime?
  createdAt DateTime @default(now())
  @@index([userId, read])
}

model AppearanceSettings {
  id          String  @id @default(cuid())
  userId      String  @unique
  user        User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  theme       String  @default("system")          // light | dark | system
  accentColor String  @default("indigo")
  textScale   String  @default("normal")
  motion      Boolean @default(true)
}

model PrivacySettings {
  id          String  @id @default(cuid())
  userId      String  @unique
  user        User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  dataSharing Boolean @default(false)
  visibility  String  @default("private")         // private | ai_only | friends
  twoFactor   Boolean @default(false)
}

// NextAuth models (Account, Session, VerificationToken) per the Prisma adapter.
```

### Memory System Design (12 Memory Types)

The Memory_System is the substrate that lets the Future_Self feel continuous and personal. Every meaningful event writes one or more typed memories; every generation reads a ranked, scoped subset.

**Storage strategy.** Memories are rows in `Memory` scoped by `userId` and tagged with one of the 12 `MemoryType` values. A `salience` weight (0..1) captures importance; `createdAt` and `lastAccessedAt` support recency/decay. Source linkage (`sourceType`/`sourceId`) ties a memory back to the originating Goal/Routine/JournalEntry.

| Memory_Type | Written when | Typical use in context |
| --- | --- | --- |
| LONG_TERM | Onboarding story/vision, "never forget" message | Stable identity anchor in every prompt |
| SHORT_TERM | Recent salient events (last few days) | Near-term continuity |
| CONVERSATION | Each chat turn (user + Future_Self) | Dialogue continuity |
| GOAL | Goal created/updated/completed | Goal-aware coaching |
| ROUTINE | Routine created/optimized; streak shifts | Habit-aware nudges |
| JOURNAL | Journal entry submitted | Reflective callbacks |
| MOOD | Mood check-in / journal mood | Emotional attunement |
| MOTIVATION | Motivation-step answers; motivational moments | Tailored encouragement |
| COMFORT | Care-step answers (what helps / never helps) | Emotional-language matching |
| RELATIONSHIP | Relationship type + persona selection | Archetype voice |
| PROGRESS | KPI milestones, streak achievements | Evidence-based affirmation |
| INSIGHT | Reflection_Engine outputs | Behavioral insight recall |

**Retrieval strategy.** `retrieve(userId, query)` returns a ranked list using a pure scoring function:

```
score(memory) = salience
              * recencyDecay(now - memory.createdAt, halfLife)
              * typeAffinity(memory.type, query.intent)
```

It always filters by `userId` first (isolation), optionally restricts to requested `types`, applies the score, sorts descending, and truncates to `query.limit`. Retrieval updates `lastAccessedAt` for selected memories. The scoring core is pure and deterministic given inputs, which makes ranking and isolation properties testable without a database or the model.

**Context assembly pipeline (Future_Self_Engine).**

```mermaid
sequenceDiagram
    participant U as User (chat)
    participant RH as /api/chat
    participant FSE as Future Self Engine
    participant MEM as Memory System
    participant PE as Persona Engine
    participant GEM as Gemini

    U->>RH: POST message
    RH->>FSE: assembleContext(userId, message)
    FSE->>PE: resolve(userId)
    FSE->>MEM: retrieve(LONG_TERM, COMFORT, GOAL, CONVERSATION, MOOD...)
    MEM-->>FSE: ranked memories (scoped)
    FSE->>FSE: buildPrompt(persona directive + memories + rules + message)
    FSE->>GEM: generate(prompt) [stream]
    GEM-->>FSE: tokens
    FSE->>FSE: enforceResponseRules(text)
    RH-->>U: stream cleaned tokens
    RH->>MEM: record(CONVERSATION: user + future_self)
```

**Prompt construction layers:** (1) Persona directive (archetype, relationship voice, tone weights → stylistic instruction, comfort/never-help words); (2) Identity anchors (LONG_TERM + "never forget"); (3) Situational memories (recent MOOD/JOURNAL/GOAL/ROUTINE/PROGRESS, ranked); (4) Conversation history (recent CONVERSATION turns); (5) Response rules; (6) the user's new message.

**Future_Self response rules (enforced in `enforceResponseRules`, a pure function):** first-person voice; warm and emotionally aware; concise (target 1-4 sentences); no meta-AI phrasing ("as an AI", "as a language model"); no "based on your profile"-style references to the underlying data; never reveal system/prompt internals. Violations are stripped or the response is regenerated; the cleaner is deterministic and unit/property-testable.

### Personality Engine (13 Traits)

The Personality_Engine maps **behavioral and scenario answers** to the 13 traits in R13.1, without ever asking a direct personality-label question (R13.2). Each onboarding question contributes weighted signals to one or more traits; `derive()` aggregates them deterministically into a `TraitProfile`.

| Trait | Primary onboarding signals (scenario/behavioral) |
| --- | --- |
| Social Energy | "Walk into a room" choice; free-Saturday choice (Identity step) |
| Confidence | Room-entry assertiveness; response-to-criticism (Life-Handling) |
| Emotional Sensitivity | Self-talk after a mistake; "misunderstood" reflection |
| Stress Response | Behavior when overwhelmed; what causes worst days (Life-Handling) |
| Motivation Style | "What thought gets you started"; intrinsic vs external satisfaction (Motivation) |
| Comfort Style | "What you need when overwhelmed"; recovery from a bad day (Care) |
| Discipline Level | Hardest part of the journey; friction points (Motivation) |
| Consistency Level | Routine/return patterns; "staying consistent" difficulty |
| Communication Preference | Motivation-message preference (compassionate vs stoic); comm-style selection |
| Relationship Preference | Relationship-type selection (Future Vision) |
| Reward Preference | "What feels best after achievement" (Motivation) |
| Burnout Indicators | Multi-select friction points + worst-day causes |
| Recovery Methods | Multi-select "what helps recover from a bad day" (Care) |

`derive()` is a pure function: given the same onboarding responses it produces the same `TraitProfile`. `update()` folds in accumulated `BehaviorSignals` (completion patterns, mood trends, journaling cadence) to evolve the profile over time (R13.4) and bumps `derivedFromVersion`. The profile is persisted (R13.3) and exposed to the Future_Self, Persona, Recommendation, and Reflection engines (R13.5).

### Onboarding Wizard Architecture

```mermaid
stateDiagram-v2
    [*] --> Step1
    Step1 --> Step2: save step (persist)
    Step2 --> Step1: previous (preserve)
    Step2 --> Step3: save step
    Step3 --> Step2: previous
    Step3 --> Step4: save step
    Step4 --> Step3: previous
    Step4 --> Step5: save step
    Step5 --> Step4: previous
    Step5 --> Step6: save step
    Step6 --> Step5: previous
    Step6 --> Generating: submit final (R11.6)
    Generating --> Result: success
    Generating --> Error: failure (R12.7)
    Error --> Generating: retry
    Result --> EditAnswers: "Edit Answers" (R12.6)
    EditAnswers --> Step1
    Result --> Generating: "Regenerate" (R12.5)
    Result --> [*]: "Accept Future Self" (R12.4 -> /dashboard)
    Step1 --> Draft: "Save draft" (R5.5)
    Draft --> Step1: resume later
```

- **State:** the wizard reducer tracks `currentStep` (1..6), accumulated `responses`, and a derived `phase` (`editing` | `generating` | `result` | `error`). Per-step forms use RHF + Zod; single-select groups keep exactly one selection (R6.5, R7.4, R11.5), multi-select chips toggle independently (R6.6).
- **Draft persistence:** advancing a step calls `saveOnboardingStep` to persist responses to `OnboardingDraft` before showing the next step (R5.3); "Previous" restores prior responses (R5.4); "Save draft" persists and allows later resume from `currentStep` (R5.5). Optional story fields accept empty values (R10.3).
- **Generation:** the final submit (R11.6) transitions to `Generating`, POSTs to `/api/generation`, which runs Personality_Engine.derive → Persona_Engine + Future_Self_Engine synthesis → Recommendation_Engine suggestions. The result state shows the persona (archetype, relationship, communication/motivation/comfort styles, core insight) and suggested goals/routines. Accept persists persona + suggestions, sets `onboardingCompletedAt`, and redirects to `/dashboard` (R12.4). Failure shows an error state with retry (R12.7).

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system - essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

The following properties cover the testable, logic-bearing parts of the system. UI rendering, layout fidelity, OAuth handshakes, and infrastructure wiring are validated separately (see Testing Strategy) and are not expressed as properties.

### Property 1: User data isolation

*For any* set of users each owning arbitrary goals, routines, journal entries, moods, memories, notifications, and settings, a scoped read or write performed for a given user SHALL only ever return or modify records whose `userId` equals that user, and SHALL never expose or mutate another user's records.

**Validates: Requirements 4.2, 4.4, 4.5**

### Property 2: Cross-user access is denied

*For any* authenticated user and *any* resource id owned by a different user, a request to read or mutate that resource SHALL be rejected with an authorization error and SHALL leave the resource unchanged.

**Validates: Requirements 4.5**

### Property 3: Registration password validation

*For any* registration input, account creation SHALL succeed only when the email is syntactically valid and not already registered, the password is at least 8 characters, the confirmation matches the password, and terms are accepted; otherwise it SHALL be rejected with a field-specific error and no account SHALL be created.

**Validates: Requirements 2.3, 2.4, 2.5, 2.6, 2.7**

### Property 4: Stored passwords are always hashed

*For any* successfully registered credentials account, the persisted password SHALL be a one-way hash and SHALL never equal the plaintext password.

**Validates: Requirements 2.3**

### Property 5: Post-auth routing respects onboarding state

*For any* user completing login or registration, the system SHALL redirect to `/setup` when `onboardingCompletedAt` is null and to `/dashboard` when it is set.

**Validates: Requirements 2.9, 3.7, 3.8**

### Property 6: Onboarding-incomplete users are confined to setup

*For any* authenticated user whose onboarding is incomplete requesting any authenticated feature route other than `/setup`, the system SHALL redirect to `/setup`.

**Validates: Requirements 4.6**

### Property 7: Unauthenticated access is redirected to login

*For any* requested route other than `/`, `/login`, or `/register`, an unauthenticated request SHALL be redirected to `/login`.

**Validates: Requirements 4.1**

### Property 8: Single-select onboarding groups retain exactly one choice

*For any* sequence of selections within a single-select onboarding question group, exactly the most recently chosen option SHALL be marked selected and all others SHALL be unselected.

**Validates: Requirements 6.5, 7.4, 11.5**

### Property 9: Multi-select chips toggle independently

*For any* sequence of toggles over a set of multi-select chips/options, each item's selected state SHALL reflect an odd/even count of its own toggles, independent of every other item.

**Validates: Requirements 6.6**

### Property 10: Advancing a step persists responses before progressing

*For any* onboarding step transition forward, the entered responses SHALL be persisted to the draft such that returning to that step (via Previous or resume) restores exactly those responses.

**Validates: Requirements 5.3, 5.4, 5.5**

### Property 11: Optional story responses are accepted when empty

*For any* combination of empty optional story-step fields, the wizard SHALL allow progression to the next step.

**Validates: Requirements 10.3**

### Property 12: Personality derivation is deterministic and complete

*For any* set of onboarding responses, `derive()` SHALL produce a trait profile that assigns a value to all 13 traits, and SHALL produce identical profiles for identical inputs.

**Validates: Requirements 13.1, 13.2, 13.3**

### Property 13: Trait derivation uses no direct personality-label inputs

*For any* onboarding response set, every derived trait SHALL be a function only of scenario/behavioral answers, such that the derivation never requires a direct personality-label field.

**Validates: Requirements 13.2**

### Property 14: Memory retrieval is user-scoped

*For any* memory store containing memories for multiple users, a retrieval for a given user SHALL return only that user's memories. This enforces the Memory_System retrieval isolation contract.

**Validates: Requirements 4.4**

### Property 15: Memory retrieval respects type and limit constraints

*For any* retrieval query specifying memory types and a limit, the result SHALL contain only memories of the requested types and SHALL contain at most `limit` items, ordered by descending relevance score. This supports the persona-context assembly that drives generation and trait-aware coaching.

**Validates: Requirements 12.2, 13.5**

### Property 16: Goal progress is consistent with milestones

*For any* goal with milestones, the goal's progress percentage SHALL equal the proportion of completed milestones (0 when there are none, 100 when all are complete), and SHALL remain within 0..100. This protects the integrity of suggested-goal tracking surfaced after generation.

**Validates: Requirements 12.3**

### Property 17: Routine completion is idempotent per day

*For any* routine and calendar day, marking completion one or more times SHALL result in exactly one completion record for that day, and the computed completion rate SHALL never exceed 100%. This protects Routine_Tracker completion-history integrity for proposed routines surfaced after generation.

**Validates: Requirements 12.3**

### Property 18: Future Self responses conform to response rules

*For any* generated model output, `enforceResponseRules` SHALL return text that contains no meta-AI phrasing (e.g., "as an AI", "as a language model"), no "based on your profile"-style data references, and is rendered in the first person. This enforces the synthesized Future_Self persona voice.

**Validates: Requirements 12.2**

### Property 19: Regeneration is stable over the same responses

*For any* fixed onboarding response set, regenerating the Future Self SHALL derive the same underlying trait profile (the synthesized persona presentation may vary), so that "Regenerate" never changes the user's inferred traits.

**Validates: Requirements 12.5, 13.1**

### Property 20: Tone weights remain within bounds

*For any* update to the AI Personality tone sliders, each persisted Tone_Weight SHALL remain within 1..100. This preserves the Tone_Weight bounds applied by the Persona_Engine.

**Validates: Requirements 13.5**

## Error Handling

- **Validation errors (forms).** Server Actions validate with shared Zod schemas and return typed field errors; RHF renders them inline (registration strength/length/match, required fields). Client and server share the same schema so client-side hints and server enforcement never diverge.
- **Auth errors.** `requireUser()` throws `AuthError` → redirect to `/login`. Cross-user access throws `ForbiddenError` → authorization error response (R4.5). Login failures return a generic "email or password is incorrect" without disclosing which field (R3.3).
- **AI generation errors.** `/api/generation` failures surface the onboarding error state with a retry control (R12.7); no partial persona is persisted on failure. `/api/chat` stream failures emit a graceful inline error turn and do not corrupt conversation history; the user turn is preserved.
- **Gemini guardrails.** Rate-limit/timeout/safety responses are caught; the engine falls back to a short, in-voice apology turn rather than leaking error text or meta-AI phrasing. `enforceResponseRules` runs on every output including fallbacks.
- **Not found / ownership.** Requesting `/goals/[id]` for a missing or non-owned goal yields a 404-style not-found page (ownership failures are treated as not-found to avoid leaking existence).
- **S3 failures.** Avatar upload and data export failures return actionable errors and never block the rest of settings; uploads use server-validated content type/size and scoped keys (`users/{userId}/...`).
- **Database errors.** Unique-constraint violations (duplicate email) map to friendly messages (R2.4); transactional writes (e.g., complete onboarding: persist persona + traits + mark complete) are atomic so a failure leaves onboarding resumable.

## Testing Strategy

The Future Self AI feature mixes pure logic that benefits from property-based testing with UI, IaC-like configuration, and external-service integration that does not. Testing is therefore split across three layers.

### Property-Based Tests (pure logic cores)

PBT applies to the deterministic, input-varying cores: data scoping in the DAL, the onboarding selection/draft state machine, the Personality_Engine derivation, the Memory_System retrieval/ranking, goal/milestone and routine-completion math, the response-rule cleaner, and registration validation.

- Library: **fast-check** with the project's test runner (Vitest).
- Minimum **100 iterations** per property test.
- Each property test references its design property with a tag comment:
  `// Feature: future-self-ai, Property {number}: {property_text}`
- Engines are tested against in-memory fakes for the DAL so isolation/retrieval properties run without a live database, and without calling Gemini.
- Properties 1-20 above each map to exactly one property-based test.

### Unit and Example Tests

- Specific examples and edge cases: password-strength indicator transitions, "Remember Me" session extension, duplicate-email rejection message, single empty-vs-whitespace journal/story inputs, milestone-progress boundaries (0 and 100), notification read toggling.
- The response-rule cleaner gets targeted examples for known bad phrasings in addition to its property test.

### Integration and Smoke Tests (not PBT)

- **Auth flows:** Credentials + Google OAuth login, session issuance, sign-out redirect, and `proxy.ts` optimistic redirects - verified with 1-3 representative integration tests (external handshake and redirect wiring do not vary meaningfully with input).
- **Gemini integration:** 1-2 mocked-boundary tests verify the chat Route Handler streams, persists conversation memories, and applies `enforceResponseRules`; the live model is not called in CI.
- **Prisma/Postgres:** migration + a smoke test confirming scoped queries against a test database.
- **S3:** a mocked-client test for avatar upload and export key scoping.

### UI Testing (not PBT)

- **Component/snapshot tests** (React Testing Library) for the Navigation_Shell (shell present in `(app)`, absent in `(onboarding)`), feature cards, and wizard steps - validating structure and the design-token classes rather than pixel layout.
- **Design fidelity** against `stitch_future_self_vision/` screens is reviewed manually using the `screen.png` references; layout/aesthetic conformance is not expressed as automated properties.
