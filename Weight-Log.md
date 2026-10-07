# Weight Log

Page: **Weight** in the top menu (`/weight`).

## Logging

Quickest: **＋ Weight** on the [[Main Page]] (a slider starting at your last weight). Or on this page:

- Enter **weight (kg)** and a **date**. The date defaults to today in your timezone, and the weight to your last logged value.
- **One entry per day.** Logging the same date again **replaces** that day's value.
- Values are rounded to 0.1 kg.
- Validation: 20–400 kg, and no future dates. On error, nothing is saved.
- Tip shown on the page: weigh in the morning, after the toilet and before eating, for consistent numbers.

## Chart

**Weight and trend** above the history: weigh-ins as orange dots, the trend as a blue line, with the current trend labelled at the end (e.g. *83.2 kg*).

- Range: **30 days**, **90 days** (default) or **1 year** (`/weight?range=30|90|365`).
- **Hover** (or focus the chart and use **← →**): a crosshair snaps to the nearest day and a tooltip shows the date, that day's weigh-in and trend.
- **Always shown.** With no weigh-ins in the range, the axes stay (centred on your last known weight, or 75 kg if you've never logged one) with *"No weigh-ins in this period yet. Log your weight above."* A single weigh-in shows as one point with its label.
- The History table below shows the same data without hovering.

How it's built:
- On phones a compact version (340 units wide, at most ~4 date labels) replaces the wide one, so the labels stay readable — see [[Main Page]] → Phones.
- `App\Chart\WeightChart`: a pure PHP view model that turns weights + trend into SVG coordinates, clean y-ticks (0.5/1/2/5… kg, at most 6) and date ticks ending on today. Unit tested.
- `templates/weight/_chart.html.twig`: inline SVG, no chart library.
- `assets/controllers/chart_hover_controller.js`: the hover/keyboard layer (shared with the main page chart); tooltip text is set with `textContent`.
- Colours: categorical slots 1 (blue `#2a78d6`, trend) and 2 (orange `#eb6834`, weigh-ins), checked with the dataviz palette validator on the white card (lightness, chroma, colour-blind separation, contrast: all pass). Marks follow the data-viz specs: 2px line, 8px dots with a 2px surface ring, hairline gridlines, labels in text colours (never the series colour).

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
