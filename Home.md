# Calorie Tracker

An AI-powered calorie counter. You log meals by **saying what you ate in your own words**, for example:

> 400 g yogurt, 50 g jam, 50 g granola + a big tablespoon of peanut butter

An AI splits that into items and estimates grams, kcal, protein, carbs and fat for each. Precision is **not** the goal. Approximate numbers are enough, because the plan is to track weight over time and infer each person's real calorie expenditure (TDEE) from the trend.

Built with **Symfony 7.4 / PHP 8.4**, PostgreSQL, Twig + Symfony UX.

## Pages

- [[Getting Started]]: run the app locally
- [[Architecture]]: how the code is organised
- [[Landing Page]]: the front page for visitors (sign up / log in); logged-in users get their day at `/`
- [[Demo]]: "Try the demo": a read-only account with 3 months of made-up but consistent data
- [[Look and Themes]]: the "Soft" look and the five colour themes (picked in the profile)
- [[Main Page]]: overview, eaten vs burned chart (week/month/all), weekly summary, + button, the day's log
- [[Phone App]]: install it on the home screen (PWA), offline page
- [[The Cat]]: just for fun, a cat comes when you open the app (at most every 30 min) until tapped away
- [[Meal Logging]]: the core loop, from text to stored entry
- [[My Recipes]]: meals with your own numbers, logged in one tap without the AI
- [[Exercise]]: logging workouts, AI estimate or your own number
- [[Nutrition Providers]]: AI providers (`random` fake, `gemini`) and how to switch
- [[Profile]]: personal data and timezone
- [[Weight Log]]: daily weight
- [[Daily Target]]: how the daily calorie estimate works
- [[Accounts and Security]]: registration, login, access rules
- [[Admin]]: back office for managing users
- [[Testing]]: how to run and write tests
- [[Deployment]]: production on Railway
- [[TODO]]: planned work and ideas

## Status

| Feature | State |
|---|---|
| Registration / login | ✅ done |
| Email confirmation, forgot password | ✅ done |
| "Tell us about yourself" after registering (no guessing) | ✅ done |
| Log a meal in free text, AI breakdown, today's totals | ✅ done |
| Fake `random` provider for token-free local use | ✅ done |
| Gemini provider with model fallback and retries | ✅ done |
| Instant save, 5 s estimate with adjustable grams, background retries | ✅ done |
| Profile (sex, birth date, height, activity level, timezone) | ✅ done |
| Weight log | ✅ done |
| Daily target (formula estimate) on the dashboard | ✅ done |
| Weight trend + adaptive daily expenditure from own data | ✅ done |
| Weekly goal (lose / gain) and daily target | ✅ done |
| Browse previous days, log meals for an earlier time | ✅ done |
| Exercise logging (AI estimate or your own number) | ✅ done |
| Main page: overview, 14-day chart, + button, collapsible log | ✅ done |
| Admin back office (EasyAdmin) | ✅ done |
| Weight chart (weigh-ins + trend, hover) | ✅ done |
| Change a meal's date/time | ✅ done |
