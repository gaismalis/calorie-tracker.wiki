# Meal Logging

The core loop of the app: type what you ate → get an estimate → adjust if needed.

## User flow

1. On the [[Main Page]], tap **+ → 🍽 Meal**, type what you ate, e.g. *"2 eggs, toast with butter and a coffee with milk"*, optionally a **time** (empty = now), and press **Log meal**.
2. The meal is **saved immediately**, then the AI is asked for an estimate. You wait **at most 5 seconds**.
3. **If the AI answers within 5 s**, the dialog shows **"We think it's about N kcal"** with a slider to say it was less or more, and the exact grams per item under Details. See [[Main Page]] → the dialog.
   - Changes are **proportional** (half the grams, half the calories and macros); the AI isn't asked again.
   - Setting an item to **0** removes it; setting all items to 0 removes the meal.
   - **Save** stores the amounts (*"Logged ~N kcal."*); closing keeps the estimate.
4. **If the AI is slower than 5 s or fails**, you're returned to the main page right away with *"Saved. The AI is slow right now, so we'll estimate it in the background…"*. The meal shows **⏳ Estimating…** and the page **refreshes itself every 10 s** until no meal is pending.
5. Estimated meals can be changed later with **Adjust** in the day's log (Food tab).
6. Meals you eat often can be saved as a recipe with the bookmark next to *Adjust*, and logged from the ＋ Meal dialog in one tap without the AI: see [[My Recipes]].
6. **✕** deletes a meal with two clicks: the first turns it into a red trash icon, the second (within 3 s) deletes. No popup. If you don't click again, it resets after 3 s.

## Logging from a photo

The add-meal dialog has a **📷 Take photo** button next to the text. On a phone it **opens the rear camera straight away** (`capture="environment"` on the file input), so the meal is photographed when it's eaten; there's deliberately no separate gallery button. On a computer the same button opens a file picker.

- **Photo, text, or both.** With a photo the text becomes optional and turns into *"Anything the photo doesn't show? e.g. cooked in butter, large plate, 2 of them"*. At least one of the two is required (*"Tell me what you ate, or add a photo."*).
- **The browser shrinks the photo** before uploading: longest side 1600 px, JPEG quality 0.85 (`assets/controllers/meal_photo_controller.js`), e.g. 2.3 MB → 217 KB, so it uploads quickly on mobile data. A small preview with **×** to remove it. If the browser can't decode the format, the original is sent.
- **Server checks** (`MealController::uploadedPhoto()`): JPEG, PNG, WebP or HEIC/HEIF, at most **10 MB** (`App\Ai\Photo`); PHP accepts uploads up to 12 MB (`docker/php.ini`, and `make start` passes the same limits to the dev server).
- **Gemini gets the photo and the text together** and answers in the **same format** as for text: items, grams, values per 100 g, category, assumption. So the review dialog (slider, grams, label values, category) works the same. The instructions for photos (see [[Nutrition Providers]]) follow what research found about photo estimates: judge size from the plate/cutlery/glass, **include typical hidden fats** (oil, butter, dressing, sauce) and say so, and let the **text win** over the photo. A photo of a nutrition label uses its values per 100 g.
- **The photo isn't stored long-term.** It's kept in `pending_meal_photo` only until the meal is estimated, because background retries (10 s / 1 min / 10 min, manual retry) need it, and it's **deleted as soon as an estimate succeeds** or when no food was found; deleting the meal deletes it too (database cascade). The meal only remembers that it came from a photo (`meal_entry.from_photo`).
- **Meal name:** Gemini also returns a short name for the whole meal (`meal_name`, in the user's language, e.g. *"Chicken curry with rice, naan, and mango lassi"*), stored as `meal_entry.title`, **at most 60 characters** (longer ones are cut with "…", `MealEntry::TITLE_LENGTH`). Without a name from the AI (fake provider) the item names are used; meals logged before titles existed got their item names. Photo meals are shown as **"📷 Chicken curry with rice · “large plate”"** (name, then the note if any); *"📷 Photo"* only while the photo isn't estimated yet. Text meals still show what was typed.
- **Accuracy:** research on photo estimates (2025–2026) finds foods are recognised well, but **portions are often 30–40% off, mostly too low on large plates**, and invisible fats are missed. Treat the result as a starting point and adjust grams in the review; a short note ("large plate", "fried in butter") helps most. Gemini 3.5 Flash was the best of the tested flagship models at portions (arXiv 2607.16514).
- **Cost:** a photo adds about 1 120 input tokens: roughly **$0.0003 per meal** on Gemini 3.5 Flash-Lite (≈ $0.0011 per photo meal in total).

## Logging by voice (🎤 Say it)

Next to **📷 Take photo** in the add-meal dialog. Tap it and say what you ate, in any language ("for lunch I had two eggs, a slice of rye bread with butter and a big coffee with milk"; Latvian works too).

1. **Listening…** with a timer (a red pulsing dot), an example sentence, **Done** and **Cancel**. It stops on its own after **60 seconds**. The first time, the browser asks to use the microphone; if that's refused: *"Allow the microphone for this site to log by voice, or type the meal."*
2. **Working out what you said…** while the recording goes to the AI.
3. **We got this:** the foods heard, one per line, with the amounts as said:
   - two eggs
   - a slice of rye bread with butter
   - a big coffee with milk

   - **Log it** puts them in the text box ("two eggs, a slice of rye bread with butter, a big coffee with milk") and logs the meal as if typed: the normal estimate, then *"We think it's about 516 kcal"* with the slider.
   - **Fix it** puts them in the text box to edit first (e.g. a misheard word), then *Log meal* as usual.
   - **Try again** records again.

Nothing is saved until *Log it* / *Log meal*, and the recording itself is never stored: it's only sent to the AI to write down the foods. With a recipe picked, the voice text is what was added to it. Messages: *"I didn't hear any food. Try again, e.g. “two eggs and a coffee with milk”."*, *"Didn't catch anything. Check the microphone and try again."*, *"Couldn't understand the recording just now…"*. At most **30 voice messages a day** per user (then *type the meal instead*). Not in the demo (*"This is the demo, so changes aren't saved…"*). The button is hidden in browsers without microphone access.

How it works:
- `assets/controllers/voice_controller.js` records from the microphone and makes a **16 kHz mono WAV** itself (about 32 KB a second, under 2 MB a minute). WAV because every browser can make it and Gemini accepts it; Safari/iPhone recordings are MP4, which Gemini doesn't take. Two traps it avoids (and a test checks): the audio context is not stored as `this.context` (Stimulus uses that name), and the microphone source is kept on the controller (Chrome garbage-collects an unreferenced one and the recording goes silent). The audio context is created in the tap itself, since browsers keep audio started later paused.
- `POST /meals/voice` (`App\Controller\VoiceController`, CSRF token `meal_voice`, JSON in and out) checks the file (audio, at most 4 MB, `App\Ai\Recording`), counts the use (`ai_usage`, feature `voice`) and asks the `App\Voice\VoiceTranscriber`: Gemini (`GeminiVoiceTranscriber`: the recording as inline audio, answer `{transcript, foods[]}`, foods with amounts as said, in the language spoken, nothing added) or, with `NUTRITION_PROVIDER=random`, always the same breakfast. Up to 30 foods of 200 characters each.
- Tests: `tests/Functional/VoiceTest.php` (the dialog's button and panel, foods heard, nothing heard, the AI failing, only audio, CSRF, the daily limit, the demo, the recorder script), `tests/Unit/Voice/GeminiVoiceTranscriberTest.php` (the recording is sent as inline audio, the answer is cleaned up). Checked in a real browser with real Gemini, using a spoken sentence made with macOS `say` as the microphone.

## Meal states

| Status | Meaning | Dashboard |
|---|---|---|
| `pending` | Saved, waiting for the AI (background retries scheduled) | ⏳ Estimating… |
| `estimated` | Items and totals known | kcal, item table, **Adjust** |
| `failed` | All automatic retries failed | *Couldn't estimate* + **Retry** |

Only estimated meals add to the day's totals.

## Retries

`App\Meal\MealEstimation` (lifecycle shared with [[Exercise]] in `App\Estimation\EstimationWorkflow`):

| Attempt | When | Time limit |
|---|---|---|
| 1 | immediately, while the user waits | 5 s |
| 2 | 10 s later, in the background | provider default |
| 3 | 1 min after attempt 2 | provider default |
| 4 | 10 min after attempt 3 | provider default |
| then | meal marked **failed** | |

**Manual retry:** a failed meal has a **Retry** button, allowed **once per hour** (counted from the last attempt). Before that, the button is disabled with *"You can retry at HH:MM"*. A manual retry waits up to 5 s. If it fails, the meal stays failed and the hour starts again. No automatic retries follow a manual one.

Background attempts run in the **Messenger worker** (`App\Message\EstimateMeal` → `EstimateMealHandler`; exercise: `EstimateExercise`), using the Doctrine transport (`messenger_messages` table) with a `DelayStamp`. The worker runs with `make start` or `make worker` (see [[Getting Started]]). **Without a running worker, pending meals stay pending.**

Every attempt is counted on the meal (`estimation_attempts`, `last_estimation_attempt_at`). The technical reason of the last failure is stored in `last_estimation_error` and logged (`Estimation failed`), but isn't shown to the user.

## What happens on submit (`POST /meals`)

`MealController::create()` → `MealEstimation::logMeal()`:

1. CSRF check (`meal_create`). Invalid → **403**.
2. Validation (the AI is **not** called):
   - empty → *"Tell me what you ate first."*
   - over **1000 characters** → *"Please keep it under 1000 characters."*
3. Save the meal as `pending`, then estimate with a 5 s limit:
   - **estimated** → redirect to `/meals/{id}/edit`
   - **no food found** (e.g. "hello there") → the meal is **deleted**, *"I couldn't find any food in that…"*
   - **failed / too slow** → stays `pending`, first background retry queued in 10 s

In the background, "no food found" marks the meal **failed**: the user typed it a while ago and should see what happened.

## Adjusting (`GET|POST /meals/{id}/edit`)

Opens in the dialog from **Adjust** in the log, or as a page without JavaScript. The slider and Details work as above.


- Only for **estimated** meals. Pending or failed meals → back to the dashboard with *"This meal has no estimate yet."*
- Grams must be **0–5000** (`,` or `.` as decimal separator). Invalid input → the page with errors (HTTP 422) and **nothing changes**.
- **Proportional scaling** (`MealItem::changeGrams()`): the item's **per-100 g values stay the same** and kcal and macros are recalculated for the new grams (older items without stored per-100 g values: multiplied by `new grams / current grams`). The AI is **not** asked again: it's instant, free, and as accurate as the original estimate. Older items estimated at 0 g keep their values.
- **Categories:** every item is **Food** (meals, fast food, bread, fruit, non-alcoholic drinks, including alcohol-free beer), **Snack** (sweets, desserts and snack foods: chocolate, candy, cookies, cake, ice cream, tiramisu, chips) or **Alcohol** (beer, wine, spirits, cider, cocktails). Gemini sets it per item (`category` in the answer, see [[Nutrition Providers]]); the fake provider and the fallback use keyword lists in English and Latvian (`FoodCategoryGuesser`). It's per item, not per meal: "burger and 2 beers" is a food item and an alcohol item. The log tags snack and alcohol items (🍫 Snack in lavender, 🍷 Alcohol in rose, the same colours as on the chart); the adjust dialog has a category dropdown under each item to correct it. Stored in `meal_item.category` (`App\Nutrition\FoodCategory`); items logged before categories existed have none (counted as food) until the backfill categorizes them.
- **Backfill:** `php bin/console app:meal-items:categorize` categorizes items without a category: the distinct item names go to Gemini in batches of 100 (`--batch`), one cheap request per batch (`GeminiFoodCategorizer`; names it skips get a keyword guess). With `NUTRITION_PROVIDER=random`, or `--keywords`, it uses the keyword lists instead. It only touches items without a category (categories you chose stay), so it's safe to run again; if the AI fails it stops with an error and the rest is done on the next run. **Production runs it in the background on every start** (`docker/start.sh`, log lines start with `[categorize]`); after the first run it has nothing to do.
- **Correcting values from the label:** in the dialog (*Details: amounts, nutrition and time*) each item has a row of four fields, **per 100 g: kcal · P · C · F**, pre-filled with the AI's values. Type what the label says and the item's totals and the meal total update immediately (totals = grams × per-100 g ÷ 100). This changes the calories, not the amount, so the slider stays where it is. On save the server checks 0–900 kcal and 0–100 g per 100 g (otherwise HTTP 422, nothing changes), and only applies values that actually changed (`MealItem::changePer100g()`); unchanged values of older items stay exactly as they were. Items without per-100 g values (older items at 0 g) show no fields.
- **Per 100 g:** every item stores kcal, protein, carbs and fat per 100 g (`kcal_per100g` etc. on `meal_item`, nullable). They're shown on a row under each item in the log and the adjust dialog: *"per 100 g: 143 kcal · P 12.6 · C 0.7 · F 9.5"*. Items logged before these were stored work them out from their totals and grams (`MealItem::getPer100g()`); without a weight there's nothing to show.
- The browser preview (Stimulus controller `meal-adjust`) and the server use the same calculation. The server's result is what's saved.

## The day (`GET /`) and previous days (`GET /day/YYYY-MM-DD`)

The [[Main Page]] shows only the **current user's** meals whose `eaten_at` falls on the day **in the user's timezone** (see [[Profile]]), in the Food tab of the day's log, with times in that timezone. Totals and target are in the overview.

- **← / →** move one day back or forward; **Today** jumps back. There's no "→" on today.
- `/` is always today. `/day/<today>` and future dates redirect to `/`. A non-existent date (e.g. `2026-02-30`) → 404.
- Days are calendar days in the user's timezone (DST days are 23 or 25 hours).

### Logging for another day or time

The meal form has an optional **time** field (`HH:MM`):

| Where | Time empty | Time given |
|---|---|---|
| Today (`/`) | now | today at that time; a time more than 5 minutes in the future is rejected |
| Past day (`/day/…`) | **12:00** that day | that day at that time |

On a past day the form also sends the date. After logging, adjusting, retrying or deleting, you go back to **the meal's own day**, including after validation errors.

## Ownership and security

Edit, retry and delete only work for your own meals. Someone else's meal returns **404**, so it doesn't reveal that the meal exists. Each action needs its own CSRF token (`meal_edit_{id}`, `meal_retry_{id}`, `meal_delete_{id}`). Invalid token → **403**.

### Changing when a meal was eaten

The adjust page (`/meals/{id}/edit`) has **Eaten on [date] at [time]**, prefilled in your timezone. Changing it moves the meal, and **Save** takes you to its new day. Invalid date/time → *"Enter a valid date and time."*; future → *"You can't log meals in the future."* (HTTP 422, nothing changes).
