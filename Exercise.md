# Exercise

Log exercise the same way as meals: in your own words, via **+ → 🏃 Exercise** on the [[Main Page]].

## Two ways it's counted

| You write | What happens |
|---|---|
| *"played basketball for 2 hours"* | The **AI estimates** the calories, using your **latest weight** (75 kg if you've never logged one) |
| *"I had a workout and burned 600 kcal"*, *"walk, my watch says 230 kcal"* | **Your number is used as-is**, no AI call. Shown as *"as you entered"* |

Rules for "your number" (`App\Exercise\ExplicitCalories`):
- A number followed by `kcal`, `calories`, `cal`, `kilocalories` or the Latvian `kalorijas`.
- Only when there is **exactly one** such number. With several (*"run 300 kcal and swim 200 kcal"*), the AI handles it and is told to keep the numbers you gave.
- `1.200 kcal` / `1,200 kcal` (three digits after the separator) = 1200; `120,5 kcal` = 120.5.

## What "calories burned" means here

The **net** calories of the activity: what it burns **on top of** what your body uses anyway. That's what gets added to your baseline (see [[Daily Target]]). The AI is instructed to estimate net calories. A number you enter is trusted as-is, even if it came from a watch that counts slightly differently.

## Flow

Same lifecycle as meals (`App\Estimation\EstimationWorkflow`):
1. Saved immediately, then estimated with a **5 s** limit.
2. Too slow / failed → ⏳ estimating, retried in the background after **10 s, 1 min, 10 min**.
3. Still failing → *Couldn't estimate* with **Retry** (once per hour).
4. No activity found (*"watched a movie"*) → not saved: *"I couldn't find any activity in that…"*.

After an **AI estimate** the dialog shows **"We think you burned about 950 kcal"** with the slider (see [[Main Page]]). **Your own number** is saved straight away: *"Logged 410 kcal burned, as you entered."*

## Adjusting (`/exercises/{id}/edit`)

**Adjust** in the log opens the dialog: the slider scales all activities, and **Details** has kcal per activity and **when** (date + time). Setting an activity to 0 removes it; all 0 removes the entry. 0–10 000 kcal; future times are rejected.

## Providers

The same `NUTRITION_PROVIDER` as meals ([[Nutrition Providers]]):
- `gemini`: `App\Exercise\GeminiExerciseEstimator`, same model list, retries and time limit (shared `App\Ai\GeminiClient`). It sends *"Body weight: 82 kg … What I did: …"* and gets back per activity: name, minutes, kcal, assumption, `user_provided`.
- `random`: `App\Exercise\RandomExerciseEstimator` uses durations you typed (`2h`, `1,5 h`, `30 min`) or a random 20–90 min, and 4–10 kcal/min. Marked **FAKE**.

## Data

`exercise_entry` (raw text, `performed_at` in UTC, total `kcal`, status and retry fields like meals) → `exercise_item` (name, minutes, kcal, assumption). Code: `App\Entity\ExerciseEntry`, `App\Controller\ExerciseController`, `App\Exercise\*`, message `EstimateExercise`.
