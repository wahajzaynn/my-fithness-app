# Protein Ledger

A simple, single-page daily protein tracker. Target: **120g/day**, split across 5 manual slots — Breakfast, Snack, Lunch, Snack, Dinner.

No backend, no build step — it's one `index.html` file. Data is saved in your browser's `localStorage`, per day.

## Features

- Hero gauge showing grams **remaining** out of your daily target
- 5 editable meal slots — add food name + grams of protein manually
- Remove any food entry with one tap
- Auto-resets each new calendar day (yesterday's log stays saved under its own date key)
- Adjustable daily target (defaults to 120g)
- "Clear today" button to wipe the current day's log
- **Calendar view** — switch tabs to see a month grid color-coded by how close each day came to target (sage = hit target, tan = close, plain = under, red = over). Tap any day to see that day's full slot-by-slot breakdown.
- **Built-in food lookup** — type a common food name (egg, chicken breast, Greek yogurt, etc.) and its typical protein grams auto-fills. You can still overwrite the number for your actual portion. Covers ~30 everyday foods; not exhaustive.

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
