# LIFEQUEST — Project Specification
**Version:** 1.0  
**Started:** April 26, 2026  
**Author:** Hemant  
**Status:** 🔨 In active development

---

## What This Is

A personal life operating system — gamified, animated, fully persistent. Tracks every meaningful goal, habit, daily task, and life milestone across all dimensions of life. Designed to be beautiful enough to live on a portfolio and useful enough to actually use every day.

Not a product for users. Built for one person. Hosted publicly as a portfolio piece.

---

## Core Philosophy

- **Everything is a quest.** Career, body, looks, food, hobbies — all treated as game missions with XP, levels, and rewards.
- **Two types of goals:** Active (primary focus, timeline-driven) and Passive (background, ongoing habits).
- **XP is real.** Daily small tasks = low XP. Multi-month milestones = high XP. Completing a 3-month career sprint = 400 XP.
- **Rewards are physical.** Unlock a doughnut. Buy yourself the IKEA cup. Treats are tied to XP milestones.
- **Achievements are lifetime.** First handstand. First 6-pack photo. First ₹1 lakh month. These fire once, ever.
- **Data is permanent.** Everything timestamped and stored so a year-end life recap is possible.

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | Vanilla HTML + CSS + JS | No build step, hostable as a single file or small folder |
| Animations | CSS transforms + Web Animations API | GPU-accelerated, 60fps, no layout thrashing |
| Database | Supabase (PostgreSQL) | Free tier, cloud-synced, survives across devices, real timestamps |
| Auth | None (single user, anon key) | Personal tool, no login needed |
| Hosting | Netlify or Vercel | Drag and drop deploy, free, custom domain ready |
| Charts | Canvas API or lightweight SVG | No library dependency, custom-drawn radar + bar charts |

**Animation rule (non-negotiable):** Only animate `transform` and `opacity`. Never `top`, `left`, `width`, `height`, `margin`. This is the difference between 60fps and jank. Use `will-change: transform` on elements that animate frequently.

---

## Supabase Setup

### Tables

#### `quests`
| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| title | text | e.g. "CAREER STRIKE" |
| type | text | `active` or `passive` |
| category | text | career / body / looks / food / hobbies / finance |
| color | text | hex color |
| icon | text | emoji |
| xp_total | int | max XP this quest can give |
| start_date | date | |
| end_date | date | nullable |
| status | text | `active`, `upcoming`, `completed`, `archived` |
| created_at | timestamp | auto |

#### `tasks`
| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| quest_id | uuid | foreign key → quests |
| text | text | task description |
| type | text | `daily`, `milestone`, `one-time` |
| xp | int | XP awarded on completion |
| is_done | boolean | for one-time and milestone tasks |
| done_at | timestamp | nullable, set when completed |
| last_reset | date | for daily tasks — resets every 24h |
| created_at | timestamp | auto |

#### `completions`
| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| task_id | uuid | foreign key → tasks |
| completed_at | timestamp | exact timestamp |
| xp_earned | int | snapshot of XP at time of completion |
| note | text | optional, for journal/recap use |

#### `achievements`
| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| title | text | e.g. "FIRST HANDSTAND" |
| description | text | |
| category | text | |
| icon | text | emoji |
| xp | int | |
| unlocked | boolean | |
| unlocked_at | timestamp | nullable |
| created_at | timestamp | auto |

#### `rewards`
| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| title | text | e.g. "Doughnut treat" |
| xp_required | int | XP threshold to unlock |
| unlocked | boolean | |
| claimed | boolean | |
| claimed_at | timestamp | nullable |
| created_at | timestamp | auto |

#### `life_stats`
| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| category | text | career / body / looks / food / hobbies / finance |
| date | date | one row per category per day |
| xp_earned | int | XP earned that day in this category |
| tasks_done | int | tasks completed that day |

---

## Feature List

### ✅ Must have (building tonight)

- [ ] Quest timeline — active quests on main view, passive on sidebar
- [ ] To-do list inside each quest (daily + milestone tasks)
- [ ] Daily tasks reset every 24h automatically
- [ ] XP system — earn XP on task completion, level up
- [ ] Reward unlocks — physical treats tied to XP milestones
- [ ] Lifetime achievements — fire once, logged with timestamp
- [ ] Life progress charts — bar or radar per category
- [ ] Full Supabase persistence
- [ ] 60fps animations throughout
- [ ] XP popup on task completion
- [ ] Level up animation
- [ ] Streak counter per quest

### 🔜 Future updates (add as needed)

- [ ] Year-end recap page — timeline of what happened, XP per month, achievements unlocked
- [ ] Daily journal note on task completion
- [ ] Habit heatmap (GitHub-style) per category
- [ ] Mobile PWA (add to home screen)
- [ ] Quest creation UI (right now quests are hardcoded)
- [ ] Custom reward creation
- [ ] Export data as JSON for backup

---

## Quest Definitions (Initial)

### ACTIVE QUESTS

#### 1. CAREER STRIKE
- **Category:** Career
- **Color:** `#d4a847` (gold)
- **Timeline:** Apr 2026 → Jul 2026 (3 months)
- **XP:** 400
- **Goal:** Land a job or internship at a startup (ops, GTM, BD, founding team type role)
- **Milestone tasks (high XP):**
  - Define target roles clearly — 20 XP
  - Build tight 1-page resume focused on Star Work + BrownRice — 30 XP
  - Cold outreach list of 50 founders/hiring managers — 25 XP
  - Write + A/B test 3 cold email variants — 30 XP
  - 20 applications pushed in a week — 40 XP
  - Lock 5 interviews minimum — 50 XP
  - Prep 3 STAR stories from experience — 20 XP
  - **Offer/internship accepted — 185 XP** ← boss fight
- **Daily tasks (low XP):**
  - Sent at least 3 applications today — 10 XP
  - Did 30 min of LinkedIn/network research — 5 XP
  - Followed up on 1 cold email — 5 XP

#### 2. THE LOOK (Hair)
- **Category:** Looks
- **Color:** `#a855f7` (purple)
- **Timeline:** Apr 2026 → Mid-Jun 2026 (1.5 months)
- **XP:** 150
- **Goal:** Define and lock your signature hairstyle
- **Milestone tasks:**
  - Identify face shape — 10 XP
  - Research 5–7 reference hairstyles — 20 XP
  - Get haircut #1 and test — 30 XP
  - Find right product + build routine — 20 XP
  - Stick with winning style for 3 weeks — 30 XP
  - **Signature look locked — 40 XP** ← boss fight

#### 3. BODY BUILD
- **Category:** Body
- **Color:** `#e84040` (red)
- **Timeline:** Apr 2026 → Oct 2026 (6 months)
- **XP:** 350
- **Goal:** Visible body transformation — shape, strength, conditioning
- **Milestone tasks:**
  - Get baseline (weight, photos, lifts) — 15 XP
  - Pick and commit to a program (PPL / 5-3-1 / Upper-Lower) — 20 XP
  - Month 1 complete: trained 4x/week with zero misses — 50 XP
  - Month 2: protein intake dialled in (1.6–2g per kg) — 30 XP
  - Month 3: progressive overload check — 40 XP
  - Month 4–5: advanced techniques added — 50 XP
  - **Month 6: visible transformation in photos vs baseline — 60 XP** ← boss fight
  - Badminton 3x/week maintained — 85 XP (spread over 6 months)
- **Daily tasks:**
  - Hit the gym today — 10 XP
  - Hit protein target today — 5 XP
  - Played badminton today — 8 XP

### PASSIVE QUESTS (sidebar, ongoing)

#### 4. FOOD OS
- **Category:** Food
- **Color:** `#3ddc84` (green)
- **Timeline:** Apr 2027 (1 month sprint, but food awareness starts now as passive)
- **XP:** 100
- **Goal:** Build a sustainable, effortless eating system
- **Passive daily tasks (until Apr 2027 sprint):**
  - Ate at least 2 proper meals today — 3 XP
  - Avoided junk food today — 3 XP
- **Milestone tasks (Apr 2027):**
  - Track everything eaten for 1 week — 10 XP
  - Identify 3 problem areas — 15 XP
  - Design simple meal structure for Bangalore life — 25 XP
  - Meal prep experiment — 20 XP
  - **System locked in, no willpower required — 30 XP** ← boss fight

---

## XP Rewards (Treat Unlocks)

| XP Threshold | Reward |
|---|---|
| 50 XP | Favourite coffee from a good place |
| 100 XP | Doughnut treat (the good ones) |
| 200 XP | Buy one thing you've been delaying (under ₹500) |
| 350 XP | IKEA haul — buy that cup / item you've been wanting |
| 500 XP | Full day off — no guilt, do whatever |
| 750 XP | Decent dinner out, alone or with someone |
| 1000 XP | Buy something meaningful (clothes, gear, book) under ₹2000 |

---

## Lifetime Achievements

These fire once, ever. Timestamped forever.

| Achievement | Category | XP |
|---|---|---|
| 🥊 First gym session ever | Body | 50 |
| 💪 First 6-pack photo | Body | 200 |
| 🤸 First handstand | Body | 150 |
| 👐 First 40 push-ups in a row | Body | 100 |
| 💼 First internship/job offer | Career | 300 |
| 💰 First ₹1 lakh month | Finance | 500 |
| ✂️ Signature hairstyle locked | Looks | 75 |
| 🍱 Meal prepped for a full week | Food | 60 |
| 🏸 Played badminton 30 days in a row | Body | 100 |
| 🌐 First public website live | Career | 80 |
| 📩 First cold email reply | Career | 50 |

---

## Life Categories (for charts)

| Category | Color | Icon |
|---|---|---|
| Career | `#d4a847` | ⚔️ |
| Body | `#e84040` | 🏋️ |
| Looks | `#a855f7` | ✂️ |
| Food | `#3ddc84` | 🍱 |
| Finance | `#4a9eff` | 💰 |
| Hobbies | `#ff6b35` | 🎮 |

---

## File Structure (when hosted)

```
lifequest/
├── index.html          ← main app, everything lives here
├── style.css           ← extracted if needed
├── app.js              ← extracted if needed
├── supabase.js         ← Supabase client + all DB functions
├── config.js           ← Supabase URL + anon key (gitignored)
└── LIFEQUEST_SPEC.md   ← this file
```

If staying single-file: everything inlined in `index.html`.

---

## Supabase Setup Steps

1. Go to [supabase.com](https://supabase.com) → New project
2. Name it `lifequest`, pick a strong password, region: Southeast Asia (Singapore)
3. Go to **SQL Editor** → run the table creation scripts (will be provided)
4. Go to **Settings → API** → copy `Project URL` and `anon public` key
5. Paste into `config.js` or directly in `index.html`
6. Done — app is now cloud-synced

---

## Animation Performance Rules

1. **Only animate `transform` and `opacity`** — these are composited by the GPU, never trigger layout or paint
2. **Use `will-change: transform`** on elements that animate on interaction (quest cards, XP bar, popups)
3. **Use `requestAnimationFrame`** for any JS-driven animation, never `setInterval`
4. **Stagger entrance animations** with `animation-delay`, not JS timeouts
5. **Use `contain: layout style`** on the quest list container to isolate repaints
6. **Avoid animating `box-shadow` directly** — animate `opacity` of a pseudo-element shadow instead
7. **Test with Chrome DevTools → Performance tab** — look for green frames at 60fps, no red/yellow spikes

---

## Year-End Recap (future feature)

At end of Dec each year, generate a page showing:
- Total XP earned that year
- XP per category (bar chart)
- All achievements unlocked (with dates)
- Daily task streaks (longest, current)
- Quests completed vs started
- Rewards claimed
- Notable timestamps (first gym session, first offer, etc.)

All data is already being stored with timestamps in Supabase — this page is just a query + render.

---

## Notes / Ideas Dump

- Add a "mood log" as a passive 2-second daily check-in (1–5 scale) — useful for recap
- Habit heatmap per category (GitHub contribution graph style) 
- Push notifications via browser Notification API for daily quest reset
- PWA manifest so it can be added to phone home screen
- Dark/light mode toggle (currently dark only — keep it that way, it fits the aesthetic)
- Consider adding a "currently reading" or "last watched" tracker under hobbies

---

*Last updated: Apr 26, 2026*  
*Next session: Supabase setup → full app rebuild with all features above*
