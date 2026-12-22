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

2. Add `{"date": "...", "title": "..."}` to the TOP of the `issues` list in `issues/index.json`.

## Editorial rules

- Exactly 5 items, about a 5-minute read in total. `what` and `why` each 2 to 4 sentences.
- Priorities: community practice (cardio, diabetes, respiratory, pain, minor ailments), big landmark trials in major journals, and Canadian guidelines or Ontario scope changes. Aim for at least one Canadian item per issue.
- Only items published in the past 7 days, unless a slow week needs one older item, which must be labelled as such. Never repeat an item from an earlier issue.
- Every number must come from a source that was actually read. No invented figures. Note honestly when a result is weaker than its headline.
- Write in your own words. Do not copy sentences from sources.
