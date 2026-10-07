# Architecture

Classic server-rendered Symfony app: controllers + Twig templates, Doctrine ORM on PostgreSQL. No separate frontend.

```
src/
├── Ai/                                GeminiClient (shared AI calls), AiEstimationException
├── Chart/
│   ├── EnergyChart.php                SVG geometry for the 14-day eaten/burned chart
│   └── WeightChart.php                SVG geometry for the weight chart
├── Command/
│   └── GeminiModelsCommand.php        app:gemini:models
├── Controller/
│   ├── Admin/                         EasyAdmin back office (see Admin page)
│   ├── DashboardController.php        main page (/, /day/…)
│   ├── DayAwareController.php         trait: local date/time parsing, back-to-day redirects
│   ├── ExerciseController.php         log / adjust / retry / delete exercise
│   ├── MealController.php             log / adjust / retry / delete meal
│   ├── ProfileController.php          /profile
│   ├── WeightController.php           /weight, delete weight
│   ├── RegistrationController.php     /register
│   └── SecurityController.php         /login, /logout
├── Energy/
│   ├── EnergyCalculator.php           best daily burn estimate: adaptive, else formula (see Daily Target page)
│   ├── EnergyEstimate.php
│   ├── AdaptiveTdeeCalculator.php     daily burn from own intake + weight trend
│   ├── AdaptiveTdee.php
│   └── WeightTrend.php                smoothed weight (10 %/day moving average)
├── Estimation/                        shared by meals and exercise: EstimationWorkflow (save → 5 s → retries),
│                                      EstimationState trait, Estimable, EstimationStatus, EstimationOutcome
├── Exercise/                          exercise estimators (Gemini/random), ExplicitCalories, ExerciseEstimation
├── Entity/
│   ├── ExerciseEntry.php / ExerciseItem.php
│   ├── User.php                       account + profile (sex, birth date, height, activity, timezone)
│   ├── WeightEntry.php                one weight per user per day
│   ├── MealEntry.php                  one logged meal (raw text + totals)
│   └── MealItem.php                   one food item within a meal
├── Form/                              Registration, Profile, WeightEntry form types
├── Meal/MealEstimation.php             meal estimation (extends EstimationWorkflow)
├── Message/                           EstimateMeal, EstimateExercise (queued background estimates)
├── MessageHandler/
├── Nutrition/                         AI layer (see Nutrition Providers page)
│   ├── NutritionEstimator.php         interface
│   ├── NutritionEstimatorFactory.php  picks implementation from NUTRITION_PROVIDER
│   ├── RandomNutritionEstimator.php   fake, no API calls
│   ├── GeminiNutritionEstimator.php   Google Gemini
│   ├── MealEstimate.php / EstimatedItem.php   value objects returned by providers
│   └── NutritionEstimationException.php
├── Profile/                           Sex, ActivityLevel enums
└── Repository/
assets/controllers/meal_adjust_controller.js   live kcal/macro preview when changing grams
assets/controllers/confirm_delete_controller.js two-click delete (✕ → red trash → delete)
assets/controllers/chart_hover_controller.js    chart crosshair + tooltip (both charts)
templates/
├── base.html.twig
├── meal/dashboard.html.twig
├── meal/edit.html.twig                "Does this look right?" page
├── registration/register.html.twig
└── security/login.html.twig
```

## Data model

```
user 1 ──── * meal_entry 1 ──── * meal_item
     1 ──── * exercise_entry 1 ──── * exercise_item
     1 ──── * weight_entry
```

**`user`**: `email` (unique, stored lowercased), hashed `password`, `roles`, `created_at`, plus the profile: `timezone` (default `Europe/Riga`), `sex`, `birth_date`, `height_cm`, `activity_level` (all nullable).

**`weight_entry`**: `date` (calendar date), `weight_kg`, `updated_at`. Unique on `(user_id, date)`.

**Time handling:** the app runs in UTC and all timestamps are stored in UTC; see [[Profile]] → Timezone.

**`meal_entry`**
| Column | Notes |
|---|---|
| `raw_text` | Exactly what the user typed. Kept so entries can be re-estimated later with a better model |
| `eaten_at` | When it was eaten (currently = time of logging) |
| `status` | `pending`, `estimated` or `failed` (see [[Meal Logging]]) |
| `estimated_by` | Which provider/model produced the numbers, e.g. `random` or `gemini:gemini-3.5-flash-lite`. Null until estimated |
| `estimation_attempts`, `last_estimation_attempt_at`, `last_estimation_error` | Retry bookkeeping |
| `kcal`, `protein`, `carbs`, `fat` | Totals, **always recomputed from the items** in PHP (`MealEntry::recalculateTotals()`), never taken from the AI |

Indexed on `(user_id, eaten_at)` for per-day queries.

**`meal_item`**: `name`, `grams`, `kcal`, `protein`, `carbs`, `fat` and `assumption` (nullable). `assumption` is what the AI had to guess, e.g. *"big tablespoon ≈ 20 g"*. It's shown to the user so they can judge the estimate.

Deleting a user cascades to their entries; deleting an entry cascades to its items.

## Design decisions

- **The AI provider sits behind an interface** (`NutritionEstimator`), so providers can be swapped by config and tests never call a real API.
- **Don't trust AI arithmetic.** Providers return per-item numbers; PHP sums them. Negative or non-numeric values from an AI are clamped to 0.
- **Store raw text and items separately**, so a single wrong item can be adjusted and old entries can be re-parsed.
- **Save first, estimate second.** What the user typed is never lost because an AI provider is slow or down.
- **Background work uses Symfony Messenger** on the Doctrine transport, so there's no extra infrastructure (no Redis or RabbitMQ).
