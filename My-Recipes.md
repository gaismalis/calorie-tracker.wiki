# My recipes

Meals you eat often (your usual yogurt bowl, a protein shake, coffee with milk) saved with **your own exact numbers**. Logging one makes the meal straight away, **without asking the AI**: no waiting, no AI cost, and exactly the numbers you entered.

## Where

- **Recipes** in the top menu → `/recipes`: your recipes by name, each with its kcal, macros and foods. **＋ New recipe** and **Edit** open the form in a popup (the same dialog as meals); **✕** deletes (click twice, as in the log).
- **Bookmark icon** next to each AI-estimated meal in the day's log (next to *Adjust*): opens the same form **filled in from that meal** (its name and every item with grams, kcal, macros and category), so you only correct what you know better, e.g. from the label. After saving you're back on that day's log with *"Saved “…” to My recipes."*. Meals that were logged from a recipe show a **filled** bookmark instead (*"From My recipes"*), with nothing to save.
- **＋ Meal** dialog: under the text box, *"Or one of your recipes (no AI):"* and a button per recipe (*"Greek yogurt bowl 323 kcal"*). One tap logs it at the time (and day) set in that dialog, then shows the usual review (*"From your recipe: 323 kcal"*) with the slider, in case you had more or less than usual. *Done* keeps it as it is. Without recipes the row isn't shown.

## The form

- **Name** (required, up to 100 characters).
- **Foods**, one block each (fits phones): name, category (*Food / Snack / Alcohol*, as in [[Meal Logging]], so snacks and alcohol still show on the chart), and **grams, kcal, protein, carbs and fat for that amount**. *＋ Add food* adds a block, *✕* removes one (the last one is cleared instead). A live **Total** line sums kcal and macros.
- Checks (`App\Recipe\RecipeInput`): a name and at least one food; each food needs a name and all five numbers (0 is fine, a decimal comma works); grams between 1 and 5000; and the numbers must be possible for the grams: at most 900 kcal per 100 g and no more grams of a macro than the food weighs. That catches typos like 120 kcal for 3 g. Completely empty blocks are ignored. Errors show under the food they belong to, with everything you typed kept.
- Limits: 30 foods per recipe, 100 recipes per user.

## The meal it logs

A normal meal entry (so it counts everywhere: totals, chart, weekly overview, [[Main Page#food-quality-ai-review|food review]]):

- text and title = the recipe's name; *estimated by* `recipe` (`Recipe::ESTIMATED_BY`);
- one item per food with exactly the recipe's numbers, plus values per 100 g calculated from them, so *Adjust* and the slider scale it like any other meal;
- the recipe isn't linked to the meal: editing or deleting a recipe later doesn't change meals already logged.

## Code

- `App\Entity\Recipe` (user, name, foods as JSON, totals, `toMealEstimate()`), `App\Recipe\RecipeItem` (one food; `toEstimatedItem()`), `App\Recipe\RecipeInput` (form checks), `App\Repository\RecipeRepository`.
- `App\Controller\RecipeController`: `/recipes`, `/recipes/new` (`?fromMeal={id}`), `/recipes/{id}/edit`, `/recipes/{id}/delete`, `/recipes/{id}/log` (POST from the meal form: its `date`, `time` and `meal_create` token come along via `formaction`).
- Templates `templates/recipe/` (`index`, `form`, `_item` for one food), recipe buttons in `templates/meal/new.html.twig`, bookmark in `templates/dashboard/_log.html.twig` (`m.bookmark_icon`).
- `assets/controllers/recipe_form_controller.js`: add/remove foods (a `<template>` with `__i__` as the index), live total.
- Table `recipe` (migration `Version20261023120042`), deleted with the user.
- Tests: `tests/Unit/Recipe/` (checks, totals, the meal it makes), `tests/Functional/RecipeTest.php` (page, create, errors, from a meal, logging without the AI, edit/delete, other users' recipes and meals → 404, limits, CSRF).
