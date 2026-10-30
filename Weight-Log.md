# Weight Log

Page: **Weight** in the top menu (`/weight`).

Three parts: an **overview** with the weigh-in form, the **chart**, and the **history by week**.

## Overview

- **Your weight**: the current **trend** in big numbers (not the latest weigh-in, which jumps around), with the last weigh-in and when it was ("85.2 kg today").
- **Since {first weigh-in}**: the change from your first weigh-in to the trend now, in green when it's in the direction of your goal, amber when it isn't.
- **Last 4 weeks**: the pace in kg/week, from the trend's change over the last 28 days (or since your first weigh-in if that's 14–27 days ago; with less, *needs 2 weeks*).
- **Goal** (from your [[Profile]]) with a status:
  - **On track**: at least half the goal's pace and no more than 1.75 times it (for *Keep my weight*: moving less than 0.2 kg/week);
  - **Slower than planned** / **Faster than planned**;
  - **Not going down yet** / **Not going up yet** (the wrong way), or **Drifting up/down** when keeping the weight.
- With no weigh-ins yet, it just invites the first one.
- Code: `App\Weight\WeightSummary` (pure, unit tested).

## Logging

Quickest: **＋ Weight** on the [[Main Page]] (a slider starting at your last weight). Or **Log a weigh-in** in the overview:

- Enter **weight (kg)** and a **date**. The date defaults to today in your timezone, and the weight to your last logged value.
- **One entry per day.** Logging the same date again **replaces** that day's value.
- Values are rounded to 0.1 kg.
- Validation: 20–400 kg, and no future dates. On error, nothing is saved.
- Tip shown on the page: weigh in the morning, after the toilet and before eating, for consistent numbers.

## Chart

**Weight and trend**: weigh-ins as small grey dots, the trend as a bold green line with a soft green fill under it, with the current trend labelled at the end (e.g. *85.5 kg*). A note under the chart explains why the trend moves slowly and sits a little behind the dots.

- Range: **30 days**, **90 days** (default) or **1 year** (`/weight?range=30|90|365`).
- **Hover** (or focus the chart and use **← →**): a crosshair snaps to the nearest day and a tooltip shows the date, that day's weigh-in and trend.
- **Always shown.** With no weigh-ins in the range, the axes stay (centred on your last known weight, or 75 kg if you've never logged one) with *"No weigh-ins in this period yet. Log your weight above."* A single weigh-in shows as one point with its label.
- The history below shows the same data without hovering.

How it's built:
- On phones a compact version (340 units wide, at most ~4 date labels) replaces the wide one, so the labels stay readable — see [[Main Page]] → Phones.
- `App\Chart\WeightChart`: a pure PHP view model that turns weights + trend into SVG coordinates, clean y-ticks (0.5/1/2/5… kg, at most 6) and date ticks ending on today. Unit tested.
- `templates/weight/_chart.html.twig`: inline SVG, no chart library.
- `assets/controllers/chart_hover_controller.js`: the hover/keyboard layer (shared with the main page chart); tooltip text is set with `textContent`.
- Colours: the app's green (`#2f855a`) for the trend, its line 3px with an 8 % fill under it (`WeightChart::trendArea`); weigh-ins grey (`#a3aca6`) with a thin white ring, so the trend stands out. Gridlines are hairlines; labels use text colours.

## History

Grouped by **week** (Monday to Sunday), newest first, about the last year (400 weigh-ins). Each week shows its dates, the **average** weight, the **change** from the week before (green toward your goal, amber away from it) and how many weigh-ins it has. Click a week to open its daily weigh-ins (with **✕** to delete); the latest week is open.

## Trend

Body weight jumps by 1–2 kg from day to day because of water, salt and food in the gut. The **trend** (`App\Energy\WeightTrend`) smooths that out:

- exponential moving average: each day the trend moves **10 %** of the way towards that day's weight (as in *The Hacker's Diet*);
- days without a weigh-in are filled by **linear interpolation** between the weigh-ins around them;
- nothing is extrapolated after the last weigh-in;
- it's calculated over all your weigh-ins, so it never starts from a single raw value.

Example: 80.0 every day, then one day 81.5 → the trend moves only to 80.15.

The trend, not the raw weight, is used for the adaptive estimate in [[Daily Target]]. **✕** deletes an entry with two clicks: the first turns it into a red trash icon, the second (within 3 s) deletes. No popup.

## Rules

- Users only see and delete their own entries. Someone else's entry ID returns 404, and an invalid CSRF token returns 403.
- The date is stored as a plain calendar date (`WeightEntry::dateOnly()`), so timezone conversion can never move it to the previous or next day.

## What it's for

- The latest weight feeds the formula estimate in [[Daily Target]].
- The weight **trend** combined with logged meals gives each person's real daily expenditure (adaptive estimate) after about two weeks.
