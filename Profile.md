# Profile

Page: **Profile** in the top menu (`/profile`).

| Field | Required | Validation | Used for |
|---|---|---|---|
| Sex | no | Male / Female | Calorie formula |
| Birth date | no | at least 13 years old, under 120 | Age in the calorie formula |
| Height (cm) | no | 100–250 | Calorie formula |
| Everyday activity | no | 5 levels describing a normal day **without workouts** (see [[Daily Target]]) | Multiplier from BMR to baseline; workouts are logged as [[Exercise]] and added on top |
| Weekly goal | yes, default *Keep my weight* | lose 1 / 0.75 / 0.5 / 0.25 kg, keep, gain 0.25 / 0.5 kg per week | Daily target (see [[Daily Target]]) |
| Timezone | **yes** | valid timezone, default `Europe/Riga` | When your day starts and ends |
| Colour theme | yes, default *Garden* | Garden, Olive, Beach, Plum or Blossom (swatches; shown right away while picking) | The app's colours, see [[Look and Themes]] |

Fields can be edited any time on the Profile page. **Log out** is at the bottom of the page (on phones it's the only place, since the top bar has no menu there). The burn estimate needs sex, birth date, height, a weigh-in and everyday activity; nothing is guessed (see [[Daily Target]]).

## Tell us about yourself (after registering)

New users go straight to **`/welcome`** after registering: sex, birth date, height, **today's weight** and **everyday activity** (5 choices with examples of a normal day, *without workouts*). All required. Saving stores the profile and the first weigh-in, so the daily target works from the first visit.

- Until it's done, every app page redirects to `/welcome` (except logout and the email confirmation link). The email-confirmation banner is hidden on this step.
- Accounts that existed before this step was added aren't forced through it (flag `user.onboarding_required`, set at registration).
- Code: `App\Controller\OnboardingController`, `App\Form\OnboardingFormType`, `App\EventSubscriber\OnboardingRedirectSubscriber`.

Invalid input returns the form with errors (HTTP 422) and **nothing is saved**.

## Timezone

- The app runs in **UTC** (`Kernel::boot()`), and every timestamp is stored in UTC.
- **"Today"** on the dashboard is midnight to midnight **in your timezone** (`User::today()`). Days with a daylight-saving change are 23 or 25 hours long.
- Meal times are **displayed** in your timezone.
- `MealEntry` converts `eatenAt` to UTC itself, because Doctrine saves a date's clock time without its timezone, which would silently shift times.

## Export your data

The **Your data** card at the bottom of the Profile page has **Export foods (JSON)**, which downloads `calorie-tracker-foods-YYYY-MM-DD.json` with everything you've ever logged. Only meals that have been estimated are included (one still waiting for the AI has no foods yet).

The file is one object keyed by **day** (in your timezone, oldest first). Each day lists its foods in the order you ate them:

```json
{
    "2026-10-20": [
        {
            "food": "Egg",
            "meal": "Egg, Toast",
            "time": "09:00",
            "category": "food",
            "grams": 100,
            "kcal": 143,
            "protein_g": 12.6,
            "carbs_g": 0.7,
            "fat_g": 9.5
        },
        { "food": "Toast", "meal": "Egg, Toast", "time": "09:00", "category": "food", "grams": 30, "kcal": 79.5, "protein_g": 2.7, "carbs_g": 14.7, "fat_g": 1 }
    ],
    "2026-10-21": [ … ]
}
```

- `meal` is the meal's name as shown in the log: the recipe or AI-given name, otherwise what you typed. `time` is when you ate it (your timezone).
- `category` is `food`, `snack` or `alcohol`.
- Numbers are rounded to 0.1. With nothing logged, the file is `{}`.
- Foods are a list rather than keys, because the same food can appear more than once in a day.
- Code: `App\Export\FoodExport`, route `app_profile_export` (`GET /profile/export`, logged-in users only, your own meals only).
