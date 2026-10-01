# Calorie Tracker

An AI-powered calorie counter. You log meals by **saying what you ate in your own words**, for example:

> 400 g yogurt, 50 g jam, 50 g granola + a big tablespoon of peanut butter

An AI splits that into items and estimates grams, kcal, protein, carbs and fat for each. Precision is **not** the goal. Approximate numbers are enough, because the plan is to track weight over time and infer each person's real calorie expenditure (TDEE) from the trend.

Built with **Symfony 7.4 / PHP 8.4**, PostgreSQL, Twig + Symfony UX.

## Pages

- [[Getting Started]]: run the app locally
- [[Architecture]]: how the code is organised
- [[Meal Logging]]: the core loop, from text to stored entry
- [[Nutrition Providers]]: AI providers (`random` fake, `gemini`) and how to switch
- [[Accounts and Security]]: registration, login, access rules
- [[Testing]]: how to run and write tests
- [[TODO]]: planned work and ideas

## Status

| Feature | State |
|---|---|
| Registration / login | ✅ done |
| Log a meal in free text, AI breakdown, today's totals | ✅ done |
| Fake `random` provider for token-free local use | ✅ done |
| Gemini provider | ✅ implemented, not yet used with a real key |
| Edit items of a logged meal | ⏳ planned |
| Profile (height, age, sex, timezone) | ⏳ planned |
| Weight log and adaptive TDEE estimate | ⏳ planned |
| Exercise logging | ⏳ planned |
| Admin back office (EasyAdmin) | ⏳ planned |
| Reports | ⏳ planned |
