# Weight Log

Page: **Weight** in the top menu (`/weight`).

## Logging

- Enter **weight (kg)** and a **date**. The date defaults to today in your timezone, and the weight to your last logged value.
- **One entry per day.** Logging the same date again **replaces** that day's value.
- Values are rounded to 0.1 kg.
- Validation: 20–400 kg, and no future dates. On error, nothing is saved.
- Tip shown on the page: weigh in the morning, after the toilet and before eating, for consistent numbers.

## History

Newest first, last 60 entries, with the change from the previous logged day (e.g. `-0.4`). **✕** deletes an entry with two clicks: the first turns it into a red trash icon, the second (within 3 s) deletes. No popup.

## Rules

- Users only see and delete their own entries. Someone else's entry ID returns 404, and an invalid CSRF token returns 403.
- The date is stored as a plain calendar date (`WeightEntry::dateOnly()`), so timezone conversion can never move it to the previous or next day.

## What it's for

- The latest weight feeds the formula-based [[Daily Target]] now.
- Later: the weight **trend** combined with logged intake gives each person's real daily expenditure (adaptive TDEE).
