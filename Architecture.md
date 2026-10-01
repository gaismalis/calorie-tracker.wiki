# Architecture

Classic server-rendered Symfony app: controllers + Twig templates, Doctrine ORM on PostgreSQL. No separate frontend.

```
src/
├── Command/
│   └── GeminiModelsCommand.php        app:gemini:models
├── Controller/
│   ├── MealController.php             dashboard, log meal, delete meal
│   ├── RegistrationController.php     /register
│   └── SecurityController.php         /login, /logout
├── Entity/
│   ├── User.php
│   ├── MealEntry.php                  one logged meal (raw text + totals)
│   └── MealItem.php                   one food item within a meal
├── Form/RegistrationFormType.php
├── Nutrition/                         AI layer (see Nutrition Providers page)
│   ├── NutritionEstimator.php         interface
│   ├── NutritionEstimatorFactory.php  picks implementation from NUTRITION_PROVIDER
│   ├── RandomNutritionEstimator.php   fake, no API calls
│   ├── GeminiNutritionEstimator.php   Google Gemini
│   ├── MealEstimate.php / EstimatedItem.php   value objects returned by providers
│   └── NutritionEstimationException.php
└── Repository/
templates/
├── base.html.twig
├── meal/dashboard.html.twig
├── registration/register.html.twig
└── security/login.html.twig
```

## Data model

```
user 1 ──── * meal_entry 1 ──── * meal_item
```

**`user`**: `email` (unique, stored lowercased), hashed `password`, `roles`, `created_at`.

**`meal_entry`**
| Column | Notes |
|---|---|
| `raw_text` | Exactly what the user typed. Kept so entries can be re-estimated later with a better model |
| `eaten_at` | When it was eaten (currently = time of logging) |
| `estimated_by` | Which provider/model produced the numbers, e.g. `random` or `gemini:gemini-2.5-flash-001` |
| `kcal`, `protein`, `carbs`, `fat` | Totals, **always recomputed from the items** in PHP (`MealEntry::recalculateTotals()`), never taken from the AI |

Indexed on `(user_id, eaten_at)` for per-day queries.

**`meal_item`**: `name`, `grams`, `kcal`, `protein`, `carbs`, `fat` and `assumption` (nullable). `assumption` is what the AI had to guess, e.g. *"big tablespoon ≈ 20 g"*. It's shown to the user so they can judge the estimate.

Deleting a user cascades to their entries; deleting an entry cascades to its items.

## Design decisions

- **The AI provider sits behind an interface** (`NutritionEstimator`), so providers can be swapped by config and tests never call a real API.
- **Don't trust AI arithmetic.** Providers return per-item numbers; PHP sums them. Negative or non-numeric values from an AI are clamped to 0.
- **Store raw text and items separately**, so a single wrong item can be fixed later (planned) and old entries can be re-parsed.
