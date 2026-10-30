# Landing Page

What visitors who aren't logged in see at **`/`**: a front page that explains the app and leads to **Sign up** / **Log in**. Logged-in users get their day at `/` as before (see [[Main Page]]), so the installed phone app still opens straight to *Today*.

## Sections

1. **Top bar:** *Log in* and *Sign up*.
2. **Hero:** "Just say what you ate.", a short pitch, *Start tracking* (→ `/register`) and *Try the demo* (→ [[Demo]]). Next to it, an app preview: a typed meal ("2 eggs, toast with butter and a latte") split into foods with kcal and macros, and the Eaten / Burned / Left summary. The app's cat waves three times and says "mrrp?".
3. **Live demo:** "Alex lost X kg in 13 weeks. Just by logging." with the weight curve over weekly calories and *Explore the demo* (see [[Demo]]).
4. **How it works:** tell it what you ate → check the estimate → watch the trend.
5. **Features:** a target that learns (with a mini eaten-vs-burned chart showing snacks and alcohol), text or photo, My recipes, weekly food review, exercise and weight, snacks and alcohol separately, on your home screen, export your data.
6. **Final call to action:** "Your next meal is a sentence away." → *Start tracking*.

The previews are plain HTML and CSS with **made-up example numbers**, not screenshots, so they stay sharp and never show anyone's data. On phones the hero stacks: text first, then the preview cards, with the cat beside the summary card. With *reduce motion* on, nothing animates (no floating cards, blinking caret or waving cat).

## Code

- `DashboardController::day()`: with no logged-in user it renders `templates/landing/index.html.twig` instead of the day.
- `config/packages/security.yaml`: `^/$` is `PUBLIC_ACCESS`; every other app page still sends visitors to `/login`.
- `templates/base.html.twig`: block `topnav` (links for visitors) and block `main_class` (the landing page uses `landing` instead of the narrow `container`).
- `assets/styles/landing.css`: loaded only by the landing page. The cat uses the app's sprite (`public/cat/cat-sprite.png`, frames 21–30 for waving, 19 for sitting).
- Tests: `tests/Functional/AuthTest.php` checks visitors get the landing page with the right links and none of the app, other pages still need a login, and logged-in users get their day.
