# SmartPlanner

> **Live demo → [smart-planner4u.vercel.app](https://smart-planner4u.vercel.app/)**

SmartPlanner is a metacognition-focused daily planner. It compares what you **planned** vs. what you actually **completed** at every time block, and turns that activity data into daily and weekly AI-driven feedback on your productivity, habits, and execution patterns. You can also type a schedule in plain natural language ("every Friday 9am yoga", "trip from 5/6 to 5/25") and the app parses it into a structured event for you.

The core loop: **log → AI analysis → self-awareness → better plan next week.**

![Demo](docs/demo.gif)

## Features

- **Planned vs. completed tracking** — Time-blocked planner (15/30 min slots) that captures both intent and reality side-by-side, making the gap between the two visible.
- **AI daily coaching** — `gemini-2.5-flash` categorizes each task into one of 10 fixed life categories and writes 3–4 sentences of feedback every day.
- **AI weekly review** — `gemini-2.5-pro` aggregates the past 7 days and produces a behavioral pattern review plus advice for the coming week.
- **Habit tracker** — Detects recurring routines automatically (3+ days a week) and renders streak progress.
- **Natural-language event entry** — Type "every Friday 9am yoga" (Korean or English) and Gemini parses it into a structured recurring event.
- **Bidirectional Google Calendar sync** — Push planner blocks to Google Calendar; pull external events back. Consecutive identical slots are merged into a single event.
- **Mindset section** — Per-day priorities, affirmations, and gratitude.

## Tech Stack

| Layer | Tech |
|---|---|
| Framework | Next.js 16 (App Router) + React 19 |
| Styling | Tailwind CSS 4 |
| Auth | Firebase Auth (Google OAuth) |
| Database | Firestore (real-time `onSnapshot`) |
| AI | Google Generative AI — `gemini-2.5-flash`, `gemini-2.5-pro`, `text-embedding-005` |
| Charts | Recharts |
| Scheduler | GitHub Actions (daily cron + manual workflows) |
| Hosting | Vercel |

## Architecture (high-level)

```
User edits time blocks (planned vs. actual)
   ↓
Firestore (real-time sync across devices)
   ↓ debounced 2s
Google Calendar (bidirectional, merged blocks)
   ↓
GitHub Actions cron (daily 06:00 UTC)
   ↓
Gemini pipeline → daily_analysis + weekly_analysis docs
   ↓
UI renders charts, habit tracker, AI feedback
```

The source code lives in a private repository. This page exists as a showcase of the project and its design.

## Author

Built by [Alice Kim](https://github.com/Alice0914) as a side project.
