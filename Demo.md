# Demo

**Try the demo** (landing page hero) and **Explore the demo** (its *Live demo* section) log a visitor into a shared demo account: **Alex**, a made-up person with **90 days** of meals, workouts and weigh-ins ending **today**. Visitors see the real app (main page, chart paging, weekly overview and food review, the day's log, recipes, weight log, profile, export) without signing up.

## The story

- Alex: male, born 1991, 180 cm, lightly active, goal *lose 0.5 kg/week*, timezone Europe/Riga.
- About **2 150 kcal a day**: breakfast (often the *Greek yogurt bowl* recipe, sometimes with a banana added), *Coffee with milk* (recipe), lunch, an afternoon snack, dinner. Pizza or a burger on Friday and Saturday, 2 beers on Friday, wine and chips on Saturday. Now and then a day isn't logged.
- Runs on Monday and Wednesday (sometimes skipped), a long walk or the gym on Saturday.
- Weighed most mornings. The weight **follows from the log**: Alex burns 2 550 kcal/day plus workouts, 7 700 kcal per kg, a little water weight in the first days, ±0.35 kg day-to-day noise. Result: about **91.5 → 85 kg** (−6 kg in 13 weeks), and the app's own adaptive target works it out from the data ("calculated from your last 27 days").
- Today only has what was eaten before now (dinner shows up in the evening).

It's random but repeatable (fixed seed), so the story is the same every day, just shifted to end today.

## Read-only, no AI

- The account is shared, so **nothing can be changed**: every form can be opened, but submitting (any POST) brings you back where you were with *"This is the demo, so changes aren't saved. Sign up to log your own meals."* From the meal/exercise dialog it reloads the whole page.
- So no meal or exercise is ever sent to the AI. The weekly food reviews are **written by code from the week's numbers** (average kcal, protein, drinks and sweets, vegetables, takeaways), with no Gemini calls or daily limit, however many weeks visitors page through.
- The banner on every page says what this is, with **Sign up**, which leaves the demo and opens registration. *Log out* also works.
- Someone already logged in who opens `/demo` stays in their own account.

## Fresh data

The account is created the first time someone opens the demo. Its data is **rebuilt when it's over an hour old or from an earlier day** (by the visitor who opens the demo then; it takes a couple of seconds), so the demo always ends today. A Postgres advisory lock makes sure only one rebuild runs at a time. Nobody can log in to it with a password (`demo@example.com`, no password hash).

## Landing page

The *Live demo* section shows **"Alex lost X kg in 13 weeks. Just by logging."**, start → end weight, the average day, meals logged, and a chart: weekly average kcal as bars, weigh-ins as a line that draws itself. It's computed from the same plan, so it always matches what visitors find in the demo, and it doesn't touch the database.

## Code

- `App\Demo\DemoPlan`: the generator (foods per 100 g, meals, recipes, workouts, weight model). Pure PHP, no database.
- `App\Demo\DemoAccount`: creates the user (`user.demo = true`), rebuilds its data (`user.demo_refreshed_at`), and gives the landing page today's plan.
- `App\Demo\DemoStory`: the landing page's numbers and chart.
- `App\Demo\DemoFoodReviewer`: the weekly reviews; `WeeklyFoodReviews` uses it for the demo user.
- `App\EventSubscriber\DemoReadOnlySubscriber`: turns the demo's POSTs into "back where you were".
- `App\Controller\DemoController`: `POST /demo` (log in, no CSRF token: the worst a forged request can do is show someone the demo) and `GET /demo/sign-up`.
- Tests: `tests/Unit/Demo/*` (the plan: 90 days, nothing after now, weight follows food, repeatable, recipes/treats/workouts; the reviewer) and `tests/Functional/DemoTest.php` (landing section, logging in, rebuild only when old and always up to today, nothing can be changed, reviews without the AI, sign-up leaves the demo, logged-in users stay themselves).
