# Nutrition Providers

The same provider setting (`NUTRITION_PROVIDER`) is used for meals and for [[Exercise]]. All Gemini calls go through `App\Ai\GeminiClient` (model list, retries, time limit); `GeminiNutritionEstimator` and `GeminiExerciseEstimator` only add their instructions and response format.

A *nutrition provider* turns free text into an approximate per-item breakdown. All providers implement:

```php
interface NutritionEstimator
{
    /** @throws NutritionEstimationException */
    public function estimate(string $mealDescription, ?float $timeLimit = null): MealEstimate;
}
```

`$timeLimit` is how many seconds the **whole** estimate may take, including retries and fallbacks. [[Meal Logging]] passes `5` while the user waits and `null` (the provider default) in the background.

`MealEstimate` holds a list of `EstimatedItem` (`name`, `grams`, `kcal`, `protein`, `carbs`, `fat`, `assumption`) and an `estimatedBy` string that is stored on the entry.

## Choosing a provider

Set `NUTRITION_PROVIDER` (in `.env.local` to override the default):

| Value | Provider | Cost |
|---|---|---|
| `random` *(default)* | `RandomNutritionEstimator`, fake numbers | Free, no network |
| `gemini` | `GeminiNutritionEstimator`, Google Gemini API | Paid API usage |

`NutritionEstimatorFactory` reads the variable and returns the matching service. An unknown value fails with `Unknown NUTRITION_PROVIDER "…"`.

## `random`: fake provider for development

Use it to click through the app without spending tokens.

- **Splits** the text into items on `,` `;` `+` `&`, new lines, `and` and the Latvian `un`. A comma between digits is treated as a decimal separator: `12,5 g butter` stays one item.
- **Grams:** uses the amount you typed (`400 g`, `50g`, `12,5gr`). If there is none, it picks a random 30–300 g and sets the assumption to *"random portion (fake provider)"*.
- **Macros:** random but in realistic ranges per 100 g (protein 0–25, carbs 0–60, fat 0–30), scaled to the portion.
- **kcal** is derived from the macros (4·P + 4·C + 9·F), so totals are always consistent.
- `estimatedBy` = `random`. The dashboard shows these entries with a **FAKE** badge.
- It accepts a `Random\Randomizer`, so a seeded engine gives repeatable output.

## `gemini`: Google Gemini

1. Create an API key at https://aistudio.google.com/apikey, in the **Google Cloud project that has billing / prepaid credit**.
2. In `.env.local`:
   ```
   NUTRITION_PROVIDER=gemini
   GEMINI_API_KEY=your-key
   # optional, default: gemini-3.5-flash-lite,gemini-3.5-flash
   GEMINI_MODEL=gemini-3.5-flash-lite,gemini-3.5-flash
   ```
3. List the models your key can use:
   ```bash
   php bin/console app:gemini:models
   ```

### Model fallback and retries

`GEMINI_MODEL` is a **comma-separated list tried in order**. Gemini models are often overloaded (HTTP 503), so a single model makes meal logging fail regularly.

| What happens | Behaviour |
|---|---|
| 503, 429, 500, 504 (overload / rate limit) | Retry the **same model once** after 1 s, then move to the next model |
| 404 (model retired), timeout, network error | Move to the next model immediately |
| No candidate (e.g. blocked), invalid JSON, missing `items` | Move to the next model immediately |
| 400, 401, 403 (bad key or request) | **Fail immediately.** Another model won't help |
| Every model failed | `NutritionEstimationException` listing every attempt, e.g. `All Gemini models failed. model-a: Gemini returned HTTP 503: … \| model-b: …` |

Each attempt has a 20 s idle timeout and a 25 s maximum.

**With a time limit** (e.g. 5 s): each request is capped at the remaining time. A retry wait that wouldn't leave at least 0.5 s for the next attempt is skipped (it moves to the next model instead). When less than 0.5 s remains, it stops with `Time limit of 5s reached. …` listing the attempts so far. Time and waits go through Symfony's `ClockInterface`, so tests run instantly with `MockClock`. The model that actually answered is stored in `estimatedBy` (`gemini:<modelVersion>`).

**Why `gemini-3.5-flash-lite` first?** Measured on 2026-10-01:

| Model | Result |
|---|---|
| `gemini-3.8-flash` (`gemini-flash-latest`) | Mostly 503, overloaded |
| `gemini-3.7-flash` | 503 / timeouts |
| `gemini-3.5-flash` | Works, 3–22 s (it "thinks" before answering) |
| `gemini-3.5-flash-lite` | Works, ~1–2 s, comparable estimates |
| `gemini-2.5-flash` | 404, retired for new users |

Approximate numbers are the goal, so the fast model wins. Put a stronger model first in `.env.local` if you prefer quality over speed.

### Request

One `POST …/v1beta/models/{model}:generateContent` per attempt, using Symfony HttpClient. The key goes in the `x-goog-api-key` header. The request contains:
- system instructions: split the text into items and give each item's **grams** plus **kcal, protein, carbs and fat per 100 g** (per 100 ml for drinks, ml used as grams); use the user's quantities; state guessed portions in `assumption`; answer in the user's language; return no items if there's no food;
- **photos:** a meal photo is sent as an `inlineData` part (base64, its MIME type) **before** the text (`GeminiClient::generateJson(..., $photos)`); without text the text part says *"(No description: estimate the meal in the photo.)"*. Instructions: identify every food and drink, estimate portions from the plate, bowl, cutlery, glass or packaging; include the cooking oil, butter, dressings and sauces such a dish typically has even when not visible (and say so in `assumption`); text adds details and wins over the photo; a nutrition label's values per 100 g are used as they are. The fake provider ignores photos (a photo alone becomes one random "Food from the photo" item);
- **brands:** if the user names a specific brand or product ("Snickers", "Lidl Milbona skyr"), Gemini uses that product's label values as it knows them and puts the product in the item name; vague amounts like "1 pack" become the product's usual package size. Only if it doesn't know the product does it use generic values, and the `assumption` says so ("brand not known, generic values used"). This is the model's own knowledge, **not a live lookup**: a recipe change or a very local product may be off. A live search (Gemini's Google Search grounding) would be possible but costs extra per request and is slower;
- **category** per item: `alcohol` (any alcoholic drink; alcohol-free beer isn't), `snack` (sweets, desserts, snack foods like chips) or `food` (everything else); an unknown or missing value falls back to a keyword guess from the item's name;
- `responseMimeType: application/json` + a `responseSchema`, so Gemini must return `{ "items": [ { name, grams, kcal_per_100g, protein_per_100g, carbs_per_100g, fat_per_100g, assumption, category } ] }` (`category` limited to `food`/`snack`/`alcohol`);
- no `temperature`/`topP`/`topK` and no thinking settings: Google deprecated them (newer models will answer 400), so the model's defaults are used. To tune thinking later, use `thinkingConfig.thinkingLevel` (`minimal`/`low`/`medium`/`high`, supported levels vary by model), never `thinkingBudget`.

### Response handling

- **Totals are calculated by the app** from the per-100 g values and the grams (`EstimatedItem::fromPer100g()`), so the totals and the per-100 g values always agree, and arithmetic isn't left to the model.
- Per-100 g values are capped at what's physically possible (`Per100g::plausible()`): at most 900 kcal and 100 g of each macro per 100 g.
- Values are rounded to 1 decimal; negative or non-numeric values become 0.
- Items without a name are skipped; an empty `assumption` becomes `null`.
- When the provider fails, the user sees *"Could not estimate that meal right now…"*, nothing is stored, and the full reason is logged (`var/log/dev.log`, message `Meal estimation failed`).

### Cost

About 200 input and 300 output tokens per meal (plus "thinking" tokens on non-lite models): a small fraction of a cent.

### Weekly food review

The same provider also reviews the quality of a week's food in the weekly overview (see [[Main Page#food-quality-ai-review]]). `GeminiFoodReviewer` sends the week's items as plain text, one line per item grouped by day. It returns a structured answer: `rating` (great/good/mixed/poor), `summary`, `strengths`, `suggestions`, and `nutrients` (each with a name, `low`/`high` status and a note). The answer is stored and reused until the week's food changes, so it costs about one call per user per day. That's roughly 1–3k input tokens and ~400 output tokens: still a fraction of a cent. With `random`, `RandomFoodReviewer` returns a fixed sample.

## Adding a provider

1. Create a class in `src/Nutrition/` implementing `NutritionEstimator`.
2. Register it in the `#[AutowireLocator]` map in `NutritionEstimatorFactory` under a short name.
3. Add unit tests using `MockHttpClient` (see `GeminiNutritionEstimatorTest`).
4. Document it on this page.
