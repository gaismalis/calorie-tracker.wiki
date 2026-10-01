# Weight Log

Page: **Weight** in the top menu (`/weight`).

## Logging

- Enter **weight (kg)** and a **date**. The date defaults to today in your timezone, and the weight to your last logged value.
- **One entry per day.** Logging the same date again **replaces** that day's value.
- Values are rounded to 0.1 kg.
- Validation: 20–400 kg, and no future dates. On error, nothing is saved.
- Tip shown on the page: weigh in the morning, after the toilet and before eating, for consistent numbers.

## History

Newest first, last 60 entries, with the change from the previous logged day (e.g. `-0.4`) and the **trend**.

## Trend

Body weight jumps by 1–2 kg from day to day because of water, salt and food in the gut. The **trend** (`App\Energy\WeightTrend`) smooths that out:

- exponential moving average: each day the trend moves **10 %** of the way towards that day's weight (as in *The Hacker's Diet*);
- days without a weigh-in are filled by **linear interpolation** between the weigh-ins around them;
- nothing is extrapolated after the last weigh-in;
- older weigh-ins (up to 60 days before the oldest row shown) warm the trend up, so it isn't just the raw weight.

Example: 80.0 every day, then one day 81.5 → the trend moves only to 80.15.

The trend, not the raw weight, is used for the adaptive estimate in [[Daily Target]]. **✕** deletes an entry with two clicks: the first turns it into a red trash icon, the second (within 3 s) deletes. No popup.

## Rules

- Users only see and delete their own entries. Someone else's entry ID returns 404, and an invalid CSRF token returns 403.
- The date is stored as a plain calendar date (`WeightEntry::dateOnly()`), so timezone conversion can never move it to the previous or next day.

## What it's for

- The latest weight feeds the formula estimate in [[Daily Target]].
- The weight **trend** combined with logged meals gives each person's real daily expenditure (adaptive estimate) after about two weeks.
