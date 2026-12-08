# Recovery (FitDodo)

An Arabic, right-to-left fitness app that runs in the browser and installs like an app.

Live: https://recovery-alpha.vercel.app

## What it does

- Onboarding takes weight, height, age and a goal, then works out daily needs: Mifflin-St Jeor for BMR, a moderate-activity multiplier for TDEE, then +500 or -500 kcal for bulk or cut, plus protein, carbs, fat and water targets.
- A weekly plan and a workout page, with a check-in after each session.
- Nutrition: a meal plan generated from those targets, splitting calories and macros across the day with portions and tips.
- Progress: weight, measurements, personal records, streaks and badges, with the charts drawn as plain SVG.
- A coach page that answers in Arabic through the Claude API, with a system prompt built from the numbers the user entered.

## Stack

- React 18 and Vite, no component library. Styles are plain CSS plus a small set of theme tokens.
- react-router for the pages, zustand for the store, persisted to `localStorage` through a small storage helper.
- Installable PWA: a web manifest with `dir="rtl"` and `standalone` display, plus a service worker.
- Charts and progress rings are hand-built SVG. No chart dependency.

## Run it

```bash
npm install
npm run dev
```

`npm run build` writes `dist/`.

The coach page posts to `/api/claude` in dev and to `https://api.anthropic.com/v1/messages` in production. No key ships in the bundle, so a fork needs its own proxy or key handling for the coach to answer.

## Layout

| Path | What it is |
| --- | --- |
| `src/pages/` | Home, Plan, Workout, Nutrition, Progress, Coach, Care, Onboarding |
| `src/components/` | Bottom nav, header, charts, progress ring, check-in and workout modals, a YouTube search card |
| `src/store/useStore.js` | The zustand store: profile, daily log, streaks, weights, measurements, records, badges |
| `src/utils/calc.js` | BMR/TDEE and macro maths, and the meal plan generator |
| `src/utils/storage.js` | JSON-safe `localStorage` get/set helpers |
| `public/sw.js` | Service worker for the installable app |
