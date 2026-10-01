# Main Page

What you see after logging in (`/`), or for a past day (`/day/YYYY-MM-DD`). Top to bottom:

## 1. Day navigation

**← / →** move one day back or forward; **Today** jumps back. There's no "→" on today. See [[Meal Logging]] → previous days.

## 2. Overview

| | Shows |
|---|---|
| **Eaten** | kcal of the day's estimated meals |
| **Burned** | baseline + the day's logged exercise, e.g. *3 244 kcal · incl. 750 exercise*. "unknown yet" when there's no estimate (see [[Daily Target]]) |
| **Left / Over** | target − eaten, e.g. *1 402 of ~2 694 kcal*; turns into **Over** (red) above the target |

Below: a progress bar (eaten vs target), **protein / carbs / fat** for the day, the goal line (*"Goal: lose 0.5 kg/week, so ~550 kcal/day below what you burn."*) and how the numbers were worked out (formula or own data, and how many days until the own-data estimate).

## 3. Last 14 days chart

Two lines per day, ending on the day you're looking at:
- **Burned** (blue): baseline + that day's logged exercise. Only shown once there's an estimate.
- **Eaten** (orange, with dots): days without logged meals have **no point** (unknown, not zero), so the line has gaps.
- Today is marked *"(so far)"* in the tooltip, because the day isn't over.

Hover (or focus and use ← →) for a tooltip with the date, eaten and burned. Same chart rules and colours as the weight chart ([[Weight Log]] → Chart). Code: `App\Chart\EnergyChart`, `templates/dashboard/_chart.html.twig`, generic hover controller `assets/controllers/chart_hover_controller.js`.

## 4. The day's log

A collapsible section, **closed by default**, titled e.g. *"Today's log · 2 meals · 1 activity"*. Inside are two tabs:
- **Food**: every meal with time, what you typed, kcal, items (g, kcal, P/C/F, assumptions), **Adjust**, ✕ delete.
- **Exercise**: every activity with time, what you typed, kcal burned, items (minutes, kcal, assumptions), **Adjust**, ✕ delete.

It **stays open on the same tab** after you delete, retry or adjust something from it (those actions come back with `?log=food` / `?log=exercise`, which opens the log on that tab and scrolls it into view). It also **opens by itself** when something needs attention (⏳ estimating, or *Couldn't estimate* with **Retry**), on the tab where that is. While something is estimating, the page refreshes every 10 s.

## 5. The + button

Floating **+** at the bottom right → **🍽 Meal** or **🏃 Exercise** → a dialog with a text box and an optional time (empty = now; on a past day empty = 12:00). Escape, **Cancel** or a click outside closes it.

- Meal: see [[Meal Logging]].
- Exercise: see [[Exercise]].

## Code

`App\Controller\DashboardController` (routes `app_dashboard`, `app_day`), templates in `templates/dashboard/` (`_overview`, `_chart`, `_log`, `_add`, `_retry`, `_macros`), Stimulus controllers `add_entry`, `tabs`, `chart_hover`, `confirm_delete`.
