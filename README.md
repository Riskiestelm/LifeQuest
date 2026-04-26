# LIFEQUEST

A personal life operating system — gamified, animated, fully persistent.

Built for one person. Published as a portfolio piece.

## What it is

Every goal, habit, daily task, and life milestone across all dimensions of life — career, body, looks, food, relationships, finance — treated as game missions with XP, levels, and rewards.

## Versions

| File | What changed |
|---|---|
| `v1-lifequest.html` | First build — timeline view, 4 quests, XP system, localStorage |
| `v2-lifequest.html` | Supabase persistence, AI task builder, FIND HER quest, add custom quests, photo proof placeholder |

## Stack

- Vanilla HTML + CSS + JS — no framework, no build step
- Supabase (PostgreSQL) — cloud persistence, timestamps for year-end recap
- Anthropic Claude API — AI task breakdown
- Netlify — hosting

## Features

- Active + passive quests with milestone and daily tasks
- XP system with level progression (Recruit → Legend)
- Physical reward unlocks tied to XP milestones
- One-time lifetime achievements
- Life progress chart per category
- AI-powered task builder — type a goal, Claude asks clarifying questions, generates action steps
- Full data persistence — year-end recap possible from stored timestamps

## Running locally

Just open any `.html` file in a browser. No build step needed.

For Supabase + AI features to work, add your keys directly in the file:
- `SURL` + `SKEY` — from supabase.com → Settings → API
- Anthropic API key — from platform.anthropic.com → API Keys

## Roadmap

- [ ] Photo/proof upload on task completion
- [ ] Habit heatmap per category (GitHub contribution style)
- [ ] Year-end recap page
- [ ] Mobile PWA
- [ ] Quest creation fully AI-driven (name + dates only)

---

*Started: April 26, 2026*
