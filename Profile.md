# Profile

Page: **Profile** in the top menu (`/profile`).

| Field | Required | Validation | Used for |
|---|---|---|---|
| Sex | no | Male / Female | Calorie formula |
| Birth date | no | at least 13 years old, under 120 | Age in the calorie formula |
| Height (cm) | no | 100–250 | Calorie formula |
| Everyday activity | no | 5 levels, **without workouts** (see [[Daily Target]]) | Multiplier from BMR to baseline; workouts are logged as [[Exercise]] |
| Weekly goal | yes, default *Keep my weight* | lose 1 / 0.75 / 0.5 / 0.25 kg, keep, gain 0.25 / 0.5 kg per week | Daily target (see [[Daily Target]]) |
| Timezone | **yes** | valid timezone, default `Europe/Riga` | When your day starts and ends |

All fields except timezone are optional. With just a weigh-in the app already estimates what you burn, using defaults for missing details (see [[Daily Target]]); each detail you add makes it more accurate.

Invalid input returns the form with errors (HTTP 422) and **nothing is saved**.

## Timezone

- The app runs in **UTC** (`Kernel::boot()`), and every timestamp is stored in UTC.
- **"Today"** on the dashboard is midnight to midnight **in your timezone** (`User::today()`). Days with a daylight-saving change are 23 or 25 hours long.
- Meal times are **displayed** in your timezone.
- `MealEntry` converts `eatenAt` to UTC itself, because Doctrine saves a date's clock time without its timezone, which would silently shift times.
