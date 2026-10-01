# Nutrition Providers

A *nutrition provider* turns free text into an approximate per-item breakdown. All providers implement:

```php
interface NutritionEstimator
{
    /** @throws NutritionEstimationException */
    public function estimate(string $mealDescription): MealEstimate;
}
```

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

1. Create an API key at https://aistudio.google.com/apikey.
2. In `.env.local`:
   ```
   NUTRITION_PROVIDER=gemini
   GEMINI_API_KEY=your-key
   # optional, default: gemini-flash-latest
   GEMINI_MODEL=gemini-flash-latest
   ```
3. List the models your key can use:
   ```bash
   php bin/console app:gemini:models
   ```

**How it works:** one `POST …/v1beta/models/{model}:generateContent` call using Symfony HttpClient. The key goes in the `x-goog-api-key` header. The request contains:
- system instructions: estimate realistic typical values, use the user's quantities, state guessed portions in `assumption`, answer in the user's language, return no items if there's no food;
- `responseMimeType: application/json` + a `responseSchema`, so Gemini must return `{ "items": [ … ] }`;
- `temperature: 0.2` and a 30 s timeout.

**Response handling:**
- Values are rounded to 1 decimal; negative or non-numeric values become 0.
- Items without a name are skipped; an empty `assumption` becomes `null`.
- `estimatedBy` = `gemini:<modelVersion>` as reported by the API.
- These all throw `NutritionEstimationException`, which the user sees as a friendly error: missing key, network error, non-200 status (e.g. `HTTP 429: Quota exceeded`), no candidate (e.g. blocked for safety), invalid JSON, missing `items`.

## Adding a provider

1. Create a class in `src/Nutrition/` implementing `NutritionEstimator`.
2. Register it in the `#[AutowireLocator]` map in `NutritionEstimatorFactory` under a short name.
3. Add unit tests using `MockHttpClient` (see `GeminiNutritionEstimatorTest`).
4. Document it on this page.
