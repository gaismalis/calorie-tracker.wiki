# Main Page

What you see after logging in (`/`), or for a past day (`/day/YYYY-MM-DD`). Top to bottom:

## 1. Day navigation

**← / →** move one day back or forward; **Today** jumps back. There's no "→" on today. See [[Meal Logging]] → previous days.

## 2. Overview

| | Shows |
|---|---|
| **Eaten** | kcal of the day's estimated meals |
| **Burned** | baseline + the day's logged exercise, e.g. *3 244 kcal · incl. 750 exercise*. "unknown yet" when there's no estimate (see [[Daily Target]]) |
| **Left / Over** | target − eaten, e.g. *1 402 of ~2 694 kcal*, in the middle of the **calorie ring**; turns into **Over** (in the "ate more" colour) above the target |

The ring fills with what's been eaten of the target, in the theme's main colour, and turns to the "ate more" colour once the target is passed (see [[Look and Themes]]). *Eaten* and *Burned* sit beside it (below it on phones). Below: **protein / carbs / fat** for the day, each with a bar and its share of the day's calories (*76 g · 29% of kcal*; protein and carbs 4 kcal/g, fat 9), the goal line (*"Goal: lose 0.5 kg/week, so ~550 kcal/day below what you burn."*) and how the numbers were worked out (formula or own data, and how many days until the own-data estimate).

## 3. Eaten vs burned chart

What you ate each day against what you **burned** that day, ending on the day you're looking at.

**Period buttons: Week · Month · All** (top right of the card):

| Button | Shows |
|---|---|
| **Week** (default) | the last 7 days, a bar per day |
| **Month** | the last 30 days, a bar per day |
| **All** | from the first logged meal (at least a week). Longer than ~3 months (92 days): **a bar per week**, rounded to whole weeks, with eaten and burned as **averages per logged day** of that week, so a weekly bar reads like a typical day. The line under the title says *"Since 12 May 2026 · one bar per week, averages per logged day"*. |

The buttons link to the same page with `?chart=week|month|all`, inside a Turbo Frame (`period`, around this card and the weekly overview below), so only those two cards reload: no scrolling, the address stays the same. The choice isn't stored, so a refresh shows the week again. Unknown values fall back to the week. On a past day the buttons keep that day (`/day/2026-10-01?chart=month`). Note: burned for past days uses today's everyday-burn estimate plus that day's exercise, so on long ranges the burned line is mostly flat.

**Paging (‹ ›)** under the title, for Week and Month: **‹** goes one period back (7 or 30 days), **›** forward again. The label says *"Last 7 days"* on the latest page and the date range on earlier ones (*"10 – 16 Oct"*). ‹ is greyed out once the page reaches the first logged meal, › on the latest page (never past the day you're looking at). The links add `?chartTo=YYYY-MM-DD` (the last day shown) inside the same `period` frame, so **the weekly overview below moves with the chart**; the latest page has no date. A date later than the latest page, or an invalid one, shows the latest page. Switching Week/Month/All goes back to the latest page; All has no paging.

It answers "did I eat more or less than I burned?" at a glance.

- **Bar** = kcal eaten that day. **Green** (`#3f8f62`) = less than burned, **soft amber** (`#e9a85a`) = more: a calm palette that goes with the [[Weight Log]] page, and the amber is much lighter than the green, so the two stay apart even without colour vision. Amber bars also get a **+N** label above them (kcal more than burned) when the bars are wide enough (at least 36 units per bar: a week, also on phones; not a month), so the meaning doesn't depend on colour alone. Eating exactly what you burned (rounded to whole kcal) counts as green.
- **Rose top part of a bar** = kcal from **alcoholic drinks** that day (items in the *Alcohol* category, see [[Meal Logging]]); on weekly bars the average per logged day. Dusty rose (`#cf6f80`), with a thin white gap below it; the legend shows *Alcohol* only when there is some, and the tooltip adds *"of it alcohol"*. Data: `MealEntryRepository::dailyCategoryIntake()`.
- **Lavender part right below it** = kcal from **snacks** that day (items in the *Snack* category: sweets, desserts, chips, …). It sits at the top of the bar on days without alcohol, and on weekly bars it's the average per logged day. The colour is soft lavender (`#a48bcf`). All chart colours are CSS variables on `.energy-chart` (`--under`, `--over`, `--snack`, `--alcohol`, `--unknown`). The legend shows *Snacks* only when there are some, and the tooltip adds *"of it snacks"*. Together with alcohol it never makes the bar taller than what was eaten.
- **Dark mark** across each day = kcal burned that day: baseline + that day's logged exercise. Workout days have a higher mark.
- The comparison is deliberately with **burned, not the daily target**. The target includes the weekly goal (e.g. −550 kcal/day to lose 0.5 kg/week), and comparing with it made a day where you ate a bit less than you burned look "500 over". The target lives in the overview card above (Left / Over).
- **No bar** = no meals logged that day (unknown, not zero).
- **Today** is drawn faded and marked *"(so far)"*, because the day isn't over.
- **Before there's a burn estimate** (profile incomplete): plain blue bars, no burned marks, and a note saying "Burned" appears once we can estimate what you burn.
- The y-axis always starts at 0, as bars must.

Hover (or focus and use ← →) for a tooltip: date, eaten, burned, and how much more or less than burned.

On phones a **compact version** is shown instead (see *Phones* below): at most ~4 date labels instead of ~6, same data and tooltips. Code: `App\Chart\EnergyChart` (pure geometry, unit tested), `templates/dashboard/_chart.html.twig`, generic hover controller `assets/controllers/chart_hover_controller.js`. Burned per day is computed in `DashboardController::charts()` with `EnergyEstimate::burnedWith()`; the period lengths are `DashboardController::CHART_PERIODS`, the first meal comes from `MealEntryRepository::firstMealDay()`.

## 3b. Weekly overview

A card under the chart: how **the chart's last 7 days** went. The chart and this card always show the same week and page together (one Turbo Frame `period`, one `?chartTo=`):

- **Latest page:** both say *"Last 7 days"*. The chart shows the 7 days up to today (today faded); the overview's numbers and its AI review cover the same days **but leave out today**, since it isn't over (so 6 days: *"Meals logged on 5 of 6 days (today counts once it's over)"*). When browsing a past day, that day is over, so all 7 days count.
- **Earlier pages:** both show the same dates (*"10 – 16 Oct"*), all 7 days.
- **‹ ›** next to the title do the same as the chart's: in Week view the links are identical. In Month view they move by a week (the chart's 30 days move with it) and the overview is the last 7 days of the chart; from All they switch to Week.
- The **food review follows the week shown**: each week gets its own review (stored, so going back to it is free; a week never reviewed before uses one of the day's 5 reviews).

- **Eaten / Burned / Difference** (kcal per day, averages): only days with logged meals count (a day without meals is unknown, not zero). Burned on those days = everyday burn + that day's logged exercise, as on the chart. Difference is green for a deficit, orange for a surplus.
- **At this pace: −0.33 kg/week** = difference × 7 ÷ 7700, next to your weekly goal, with a verdict: *on track* (within 0.1 kg/week of the goal), *losing/gaining faster* or *slower than your goal*, *not losing/gaining at this pace*, or, with a goal of keeping your weight, *drifting up/down*.
- **Weight trend:** what the smoothed weight actually did, from the day before the week to the latest trend in it (shown when the trend covers at least two of those days). It's the check on the line above: if logging says −0.3 kg/week but the trend went up, meals are probably being under-logged.
- **🍷 Alcohol / 🍫 Snacks:** total kcal of each category in the week and its share of everything eaten, e.g. *"Alcohol: 1 660 kcal (12% of what you ate)"*, or *none*.
- **Exercise:** total kcal and on how many days.
- **Meals logged on N of 7 days**; below 4 days the averages are called *rough*.
- Without a burn estimate (profile incomplete) Burned and the pace are left out with a note; with nothing logged at all the card says so.

Code: `App\Summary\WeeklySummary` (pure calculation, unit tested), built in `DashboardController::week()` (from the chart's `chartTo`; paging: `DashboardController::pages()` / `pageEnd()`; pager macro `m.pager` in `_macros.html.twig`), template `templates/dashboard/_week.html.twig`.

### Food quality (AI review)

At the bottom of the card, an AI looks at **what** you ate in those 7 days, not how much: variety, vegetables and fruit, fibre, protein, whole versus processed food, fats, sugar, salt, alcohol, and likely vitamin and mineral gaps. It shows:

- a **rating**: *Great*, *Good*, *Mixed* or *Poor*;
- a 1–2 sentence **summary**;
- **👍 Going well**: up to 3 things;
- **💡 Try**: up to 3 concrete changes with example foods, e.g. *"Add a side salad or steamed vegetables to lunch"*;
- **🔎 Keep an eye on**: up to 4 nutrients that are likely too low (↓) or too high (↑), with the foods behind it;
- a note that it's an AI's rough guide, not medical advice.

How it works:

- **What's sent:** every item of the estimated meals in the week (7 days, or 6 on the latest page, without today), grouped by day: time, name, grams, kcal, protein, carbs, fat, and *(snack)* / *(alcohol)*. It also sends your goal and, when they're set in your profile, sex and age (nutrient needs differ). Days without meals are listed as not logged, never as fasting. Nothing that identifies you (no email) is sent.
- **Needs at least 3 logged days** in the week. With fewer, it says so and doesn't ask the AI.
- **Asked once per week of food:** the review is stored (`weekly_food_review`: user, first and last day of the week, a hash of the food sent, the review, which model). Viewing the page again reuses it. The AI is asked again only when the week's food changes, e.g. a meal in it is added, edited or deleted. Since the latest week ends yesterday, that's about one AI call per day when you open the app.
- **Daily cap: 5 AI requests per user per day** (the user's local day, reset at midnight; failed requests count too). Past that, Gemini isn't asked again until tomorrow:
  - if this week already has a stored review, it's shown with a note: *"From before your latest changes to this week: you've used today's 5 food reviews, so it updates tomorrow."*;
  - if there's none (e.g. browsing back to an older week), the card says *"You've used today's 5 food reviews. Come back tomorrow for this one."*

  The count is stored in `ai_usage` (user, feature `food_review`, day, count). The limit is `WeeklyFoodReviews::DAILY_LIMIT`. The table is generic, so other AI features can get caps later.
- **Doesn't slow the page:** it's a lazy Turbo Frame (`/week/food-review?from=YYYY-MM-DD&to=YYYY-MM-DD`, at most 7 days) that loads when the card scrolls into view, showing *"Looking at what you ate…"* until then. The AI gets at most 25 seconds. If it fails, the card shows *"Couldn't review your food right now. Try again"*, and the reason is logged (`Food review failed`).
- **Provider:** the same `NUTRITION_PROVIDER` as meals: `gemini` asks Gemini, `random` shows a fixed sample review without any API call (see [[Nutrition Providers]]).

Code: `App\Review\WeeklyFoodReviews` (collects the food, reuses or asks), `FoodLog` (the text sent and its hash), `FoodReview` (the answer, cleaned up and capped), `GeminiFoodReviewer` (instructions and response schema), `RandomFoodReviewer`, `FoodReviewController`, `MealEntryRepository::itemsByDay()`, template `templates/dashboard/_food_review.html.twig`. Tests: `tests/Unit/Review/`, `tests/Functional/FoodReviewTest.php`.

## 4. The day's log

A collapsible section, **closed by default**, titled e.g. *"Today's log · 2 meals · 1 activity"*. Inside are two tabs:
- **Food**: every meal with time, what you typed, kcal, items (g, kcal, P/C/F, assumptions), **Adjust**, ✕ delete.
- **Exercise**: every activity with time, what you typed, kcal burned, items (minutes, kcal, assumptions), **Adjust**, ✕ delete.

It **stays open on the same tab** after you delete, retry or adjust something from it (those actions come back with `?log=food` / `?log=exercise`, which opens the log on that tab and scrolls it into view). It also **opens by itself** when something needs attention (⏳ estimating, or *Couldn't estimate* with **Retry**), on the tab where that is. While something is estimating, the page refreshes every 10 s.

## 5. Adding: + button / Meal and Exercise buttons, and the dialog

- **Narrow screens (phones, < 768 px):** floating **+** at the bottom right (within thumb reach) → **🍽 Meal**, **🏃 Exercise** or **⚖️ Weight**.
- **Wide screens (≥ 768 px):** the floating button is hidden; **＋ Meal**, **＋ Exercise** and **＋ Weight** buttons sit at the top right of the content, above the overview.

Both open the same **dialog**, without leaving the page:

1. **Describe it**: text box and optional time (empty = now; on a past day, empty = 12:00). The button shows *Estimating…* while the AI works.
2. **"We think it's about 762 kcal"** (exercise: *"We think you burned about 360 kcal"*), with protein/carbs/fat for meals and a **slider**:
   - *"Was it less or more? Slide to adjust."* Left = less, right = more, **100 % in the middle**.
   - Range **40 %–250 %**, logarithmic: half and double are equally far from the centre (`factor = 2.5 ^ (position / 100)`).
   - The slider scales **every item together** (grams for meals, kcal for exercise); the headline and macros update live.
   - **Details** (collapsed): date and time, plus exact grams (meals) or kcal per activity (exercise). Editing a number there moves the slider to match. 0 removes an item.
3. **Save** saves and returns to the page (log open). **Keep estimate**, Escape or a click outside keeps the AI's numbers; the page refreshes so the new entry shows. "Click outside" only counts when the press **starts** outside the dialog, so dragging a slider and letting go past the dialog's edge doesn't close it (Safari and Firefox report that as a click on the backdrop).

Exceptions:
- A calorie number **you** typed (*"gym, watch says 410 kcal"*) needs no review: saved straight away, *"Logged 410 kcal burned, as you entered."*
- AI too slow, no food/activity found, or input errors: the dialog closes and the page shows the message, as before.

### Quick weigh-in (＋ Weight / ⚖️ Weight)

*"Your weight today"* (or *"Your weight on Monday, 5 Oct"* on a past day) with a big number, **− / +** buttons (0.1 kg) and a **slider** (0.1 kg steps):

- Starts at your **last logged weight**; the slider covers **±10 kg** around it. Your **first** weigh-in starts at 75 kg with a 40–150 kg range. You can also type the number.
- If that day already has a weight: *"You logged 80.0 kg today. Saving replaces it."* (one weight per day, as on the [[Weight Log]] page).
- **Save** → *"Saved 82.9 kg."* 20–400 kg; anything else is refused.
- Route `/weight/quick` (`?date=` for a past day; future dates fall back to today); saving goes through `App\Weight\WeightRecorder`, shared with the Weight page. Stimulus: `weight_slider`.

**Adjust** in the log opens the same dialog on an existing entry (*"About 762 kcal"*, slider relative to what you logged).

### How it works

- The dialog holds a Turbo frame `entry-panel`. The + menu and Adjust links load `/meals/new`, `/exercises/new` or `/…/{id}/edit` into it; forms submit inside it.
- After an AI estimate the server redirects to the edit page with `?new=1`. It shows "We think…" and marks the form `data-reload-on-close`, so closing the dialog refreshes the page.
- Results that are a **whole page** (main page after Save, flash messages) can't simply redirect: the main page also contains the empty `entry-panel` frame, so Turbo would put that into the dialog. Instead, requests from the frame (`Turbo-Frame: entry-panel` header) are redirected to `/frame-exit?to=…`. That renders a frame whose `frame-exit` controller closes the dialog and visits the page. `to` must be a path on this site (`/…`, not `//…`).
- Without JavaScript the same URLs work as normal pages.
- Stimulus: `entry_dialog` (menu, dialog, frame), `portion_slider` (slider and live totals), `frame_exit`.

## Phones

Everything fits a 390 px wide screen without sideways scrolling:

- **Header** (< 600 px): two rows. 🥗 Calorie Tracker on top; **Today · Weight · Profile** below with **Log out** on the right. The email address is left out there to save space (wider screens still show it).
- **Charts** (< 560 px): an SVG scales to the screen, so a chart drawn 680 units wide would show its 11 px labels at about half size on a phone. Each chart is therefore drawn twice by the server: wide (`WIDTH` 680) and compact (`COMPACT_WIDTH` 340, about the width of a card on a phone, so text keeps nearly its real size). CSS (`.chart-wide` / `.chart-compact`) shows only the one that fits; the hidden one is `display: none`, so screen readers don't hear it twice. The compact chart puts its "nothing logged yet" message on two lines.
- **Adding entries:** the floating **+** (see above).

## Code

`App\Controller\DashboardController` (routes `app_dashboard`, `app_day`), templates in `templates/dashboard/` (`_overview`, `_chart`, `_log`, `_add`, `_retry`, `_macros`), Stimulus controllers `entry_dialog`, `portion_slider`, `frame_exit`, `tabs`, `scroll_into_view`, `chart_hover`, `confirm_delete`. Entry forms: `templates/meal/{new,edit}.html.twig`, `templates/exercise/{new,edit}.html.twig`.
