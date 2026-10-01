# Meal Logging

The core loop of the app.

## User flow

1. On the dashboard (`/`), type what you ate in the text box, e.g. *"2 eggs, toast with butter and a coffee with milk"*.
2. Press **Log meal**.
3. The meal appears under **Today** with:
   - the original text,
   - one row per item: grams, kcal, protein (P), carbs (C), fat (F),
   - the AI's assumptions under the item name (e.g. *"big tablespoon ≈ 20 g"*),
   - a **FAKE** badge if the numbers came from the `random` provider.
4. The **Today** totals (kcal, protein, carbs, fat) update.
5. **✕** deletes a meal (after confirming).

## What happens on submit (`POST /meals`)

`MealController::create()`:

1. Checks the CSRF token (`meal_create`). Invalid → **403**.
2. Trims the description and validates it:
   - empty → flash *"Tell me what you ate first."*
   - over **1000 characters** → flash *"Please keep it under 1000 characters."*

   In both cases the AI is **not** called.
3. Calls `NutritionEstimator::estimate($description)`.
   - On `NutritionEstimationException` (provider down, quota exceeded, invalid response): the error is logged, the user sees *"Could not estimate that meal right now…"* and **nothing is stored**.
4. If the provider found **no food** (e.g. "hello there"): flash *"I couldn't find any food in that…"* and nothing is stored.
5. Otherwise it creates a `MealEntry` with one `MealItem` per estimated item, computes the totals and saves it. Flash: *"Logged ~N kcal."*
6. Redirects back to the dashboard.

## Dashboard (`GET /`)

Shows only the **current user's** meals whose `eaten_at` falls on **today in the user's timezone** (see [[Profile]]), oldest first, with times shown in that timezone, plus summed totals and the [[Daily Target]]. `MealEntryRepository::findForDay()` loads entries and items in one query.

## Deleting (`POST /meals/{id}/delete`)

- Only the owner can delete. Someone else's meal returns **404**, so it doesn't reveal that the meal exists.
- Requires a per-entry CSRF token (`meal_delete_{id}`).

## Not yet implemented

- Editing an item's grams or macros after logging
- Choosing a different time or date for a meal
- Viewing previous days
