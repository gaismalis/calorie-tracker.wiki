# My recipes

Meals you eat often (your usual yogurt bowl, a protein shake, coffee with milk) saved with **your own exact numbers**. Logging one makes the meal straight away, **without asking the AI**: no waiting, no AI cost, and exactly the numbers you entered. A recipe can also be the **base** of a meal with extras that day ("+ 40 g granola and a banana"): then the AI estimates only the extras.

## Where

- **Recipes** in the top menu → `/recipes`: your recipes by name, each with its kcal, macros and foods. **＋ New recipe** and **Edit** open the form in a popup (the same dialog as meals); **✕** deletes (click twice, as in the log).
- **Bookmark icon** next to each AI-estimated meal in the day's log (next to *Adjust*): opens the same form **filled in from that meal** (its name and every item with grams, kcal, macros and category), so you only correct what you know better, e.g. from the label. After saving you're back on that day's log with *"Saved “…” to My recipes."*. Meals that were logged from a recipe show a **filled** bookmark instead (*"From My recipes"*), with nothing to save.
- **＋ Meal** dialog: see *Logging a recipe* below.

## Logging a recipe (＋ Meal dialog)

1. **Find it.** Under the text box, *"Your recipes (no AI):"* lists all of them by name with their kcal, about 4 rows tall, then it scrolls (*Edit* goes to the recipes page). **Typing in the text box searches them**: only recipes whose name or foods contain words starting with what you typed stay, best match first (*"greek yog"* → *Greek yogurt bowl*; *"milk"* → *Coffee with milk* and *Protein shake*, which has milk in it). Accents and case don't matter. When nothing matches, the list disappears, so ordinary meals ("2 eggs and toast") aren't in the way. Without recipes it isn't shown.
2. **Pick it.** The recipe becomes the base of the meal, shown above the text box: name, kcal and its foods (*"Greek yogurt 2% 200 g, Honey 15 g, Walnuts 20 g"*), with ✕ to drop it. What you typed to find it is cleared, and the text box becomes *"Anything extra this time? e.g. 40 g granola, a banana (optional)"*.
3. **Log meal.**
   - **Nothing added:** logged at once, **without the AI**, then the usual review (*"From your recipe: 323 kcal"*) with the slider in case you had more or less than usual; *Done* keeps it as it is.
   - **Something added** (text, or a photo of the extras): **only the extras go to the AI**. The meal is the recipe's foods exactly plus the AI's items for the extras, e.g. 323 kcal recipe + granola 180 + banana 107 = 610 kcal, then the usual review (*"We think it's about 610 kcal"*). If the AI finds no food in the extras, the recipe is still logged; if it's slow or fails, the usual background retries apply and the recipe's foods are kept every time.

The time (and day, when adding to a past day) set in the dialog apply as for any meal.

## The form

- **Name** (required, up to 100 characters).
- **Foods**, one block each (fits phones): name, category (*Food / Snack / Alcohol*, as in [[Meal Logging]], so snacks and alcohol still show on the chart), and **grams, kcal, protein, carbs and fat for that amount**. *＋ Add food* adds a block, *✕* removes one (the last one is cleared instead). A live **Total** line sums kcal and macros.
- Checks (`App\Recipe\RecipeInput`): a name and at least one food; each food needs a name and all five numbers (0 is fine, a decimal comma works); grams between 1 and 5000; and the numbers must be possible for the grams: at most 900 kcal per 100 g and no more grams of a macro than the food weighs. That catches typos like 120 kcal for 3 g. Completely empty blocks are ignored. Errors show under the food they belong to, with everything you typed kept.
- Limits: 30 foods per recipe, 100 recipes per user.

## The meal it logs

A normal meal entry (so it counts everywhere: totals, chart, weekly overview, [[Main Page#food-quality-ai-review|food review]]):

- `recipe_name` = the recipe's name; `base_items` = the recipe's foods (kept whenever the extras are estimated or re-estimated); the text (`raw_text`) = only the extras, empty without them. Title: *"Greek yogurt bowl"*, or *"Greek yogurt bowl + Granola, Banana"* with extras;
- in the log: *Greek yogurt bowl* or *Greek yogurt bowl + “40 g granola and a banana”*. A recipe logged as it is has a **filled** bookmark (*"From My recipes"*, nothing to save); with extras it has the normal bookmark, so the combination can be saved as a new recipe;
- *estimated by* `recipe` (`Recipe::ESTIMATED_BY`) without extras, otherwise the AI that estimated them;
- one item per food with exactly the recipe's numbers, plus values per 100 g calculated from them, so *Adjust* and the slider scale it like any other meal;
- the recipe isn't linked to the meal: editing or deleting a recipe later doesn't change meals already logged.

## Code

- `App\Entity\Recipe` (user, name, foods as JSON, totals, `toMealEstimate()`), `App\Recipe\RecipeItem` (one food; `toEstimatedItem()`), `App\Recipe\RecipeInput` (form checks), `App\Repository\RecipeRepository`.
- `App\Controller\RecipeController`: `/recipes`, `/recipes/new` (`?fromMeal={id}`), `/recipes/{id}/edit`, `/recipes/{id}/delete`.
- Logging: the meal form posts `recipe={id}` with the usual fields to `/meals` (`MealController::create`); `MealEstimation::logMeal(..., $recipe)` → `MealEntry::startFromRecipe()`; without extras it's applied right away, otherwise the normal estimation runs on the extras and `MealEntry::applyEstimate()` puts the base items first.
- Templates `templates/recipe/` (`index`, `form`, `_item` for one food), recipe buttons in `templates/meal/new.html.twig`, bookmark in `templates/dashboard/_log.html.twig` (`m.bookmark_icon`).
- `assets/controllers/recipe_form_controller.js`: add/remove foods (a `<template>` with `__i__` as the index), live total.
- `assets/controllers/recipe_pick_controller.js`: the list in the meal dialog (filter while typing, pick, ✕); `meal_photo_controller.js` keeps the text optional while a recipe is picked.
- Table `recipe` (migration `Version20261023120042`), deleted with the user; `meal_entry.recipe_name` and `base_items` (migration that also moved meals logged from a recipe before into these columns).
- Tests: `tests/Unit/Recipe/` (checks, totals, the meal it makes), `tests/Integration/MealEstimationTest.php` (recipe as it is without the AI; only extras sent; extras without food; retries keep the recipe once), `tests/Functional/RecipeTest.php` (page, create, errors, from a meal, the list in the meal dialog, logging as it is and with extras, edit/delete, other users' recipes and meals → 404, limits, CSRF).
