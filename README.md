# Pharmacy Update

A weekly five-item digest of new studies and guideline changes for a community pharmacist in Ontario. Static site on GitHub Pages, added to the phone Home Screen.

## How it works

- `index.html` is the whole app. It reads `issues/index.json`, then loads the newest issue.
- Each issue is one file: `issues/YYYY-MM-DD.json`.
- A scheduled task adds a new issue every Sunday evening (Toronto time) and pushes to `main`.

## Adding an issue

1. Create `issues/YYYY-MM-DD.json` (the date it is published) with this shape:

```json
{
  "date": "YYYY-MM-DD",
  "title": "Issue N · three short topics",
  "intro": "One sentence setting up the week.",
  "items": [
    {
      "tag": "Landmark trial | Canadian guideline | Guideline | Community practice",
      "headline": "Plain-language headline with the finding in it",
      "what": "What was found or changed: who, how many, the key numbers.",
      "why": "Why it matters at the counter in Ontario. Say plainly if it does not change Canadian practice.",
      "talk": "One or two sentences he could say to a physician, in quotes.",
      "source": "Journal or body",
      "published": "Mon D, YYYY",
      "url": "https://link-to-the-source"
    }
  ]
}
```

2. Add `{"id": "...", "date": "...", "title": "..."}` to the TOP of the `issues` list in `issues/index.json`. `id` is the file name without `.json`. Normally that is the date. If a file for today's date already exists, use the date plus a letter (`2026-12-22b.json`, id `2026-12-22b`) and keep `date` as the plain date.

## On-demand runs

The app has a "Find new articles" button that starts an extra run mid-week (the run's message says ON-DEMAND RUN). For those:

- Cover only items published since the most recent issue's date, and never repeat anything from earlier issues.
- 3 to 5 items is fine. Do not pad with weak or old items to reach 5.
- Title it "Update · topics" instead of "Issue N · topics", and do not advance the issue number.
- If there is nothing new worth reporting, publish nothing and say so in the final summary.

## Backend

Saved blurbs and the "Find new articles" button use the Root Supabase project: tables `pharmacy_saved`, `pharmacy_owner`, `pharmacy_refresh_log`, and the edge function `pharmacy-refresh`, which holds the scheduled task's API token as the secret `PHARMACY_FIRE_TOKEN`. The first account to sign in becomes the owner; only the owner can start runs (3 per day, 20 minutes apart).

## Editorial rules

- Sunday issues: exactly 5 items, about a 5-minute read in total. `what` and `why` each 2 to 4 sentences.
- Priorities: community practice (cardio, diabetes, respiratory, pain, minor ailments), big landmark trials in major journals, and Canadian guidelines or Ontario scope changes. Aim for at least one Canadian item per issue.
- Only items published in the past 7 days, unless a slow week needs one older item, which must be labelled as such. Never repeat an item from an earlier issue.
- Every number must come from a source that was actually read. No invented figures. Note honestly when a result is weaker than its headline.
- Write in your own words. Do not copy sentences from sources.
