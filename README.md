# Protein Ledger

A simple, single-page daily protein tracker. Target: **120g/day**, split across 5 manual slots — Breakfast, Snack, Lunch, Snack, Dinner.

No backend, no build step — it's one `index.html` file. Data is saved in your browser's `localStorage`, per day.

## Features

- Hero gauge showing grams **remaining** out of your daily target
- 5 editable meal slots — add food name + grams of protein manually
- **Quantity multiplier** — set qty (e.g. 3 eggs) and the grams multiply automatically
- **Click any logged food to edit** its name or grams inline
- Remove any food entry with one tap
- Auto-resets each new calendar day (yesterday's log stays saved under its own date key)
- Adjustable daily target (defaults to 120g)
- "Clear today" button to wipe the current day's log
- **Calendar view** — switch tabs to see a month grid color-coded by how close each day came to target (sage = hit target, tan = close, plain = under, red = over). Tap any day to see — and edit — that day's food, slot by slot. Useful for catching up on a day you forgot to log.
- **Streak counter** — tracks consecutive days you hit your target
- **7-day average** — your average daily protein over the last week (only counts days you actually logged)
- **Yesterday note** — a quick callout on whether you hit or missed your target the day before
- **Built-in food lookup** — type a common food name (egg, chicken breast, Greek yogurt, shawarma, hummus, labneh, etc.) and its typical protein grams auto-fills. Covers ~80 foods including Middle Eastern / Emirati staples. You can still overwrite the number for your actual portion.
- **Calories, carbs, and fat** — shown automatically for any food matched from the built-in database (informational only — protein stays the one tracked goal with the gauge/target). Manually-typed foods only track protein, since there's no way to know their full nutrition automatically.
- **Export your data** — download everything you've logged as JSON or CSV, anytime, from the Today tab

## Run it locally

Just open `index.html` in any browser. No install needed.

## Host it free on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under "Build and deployment", set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`.
4. Save. Your tracker will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Notes

- Data is stored locally in your browser only — it won't sync across devices unless you open the same browser/profile.
- Clearing browser data/localStorage will erase your logged history.
