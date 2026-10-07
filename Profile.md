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

Fields can be edited any time on the Profile page. The burn estimate needs sex, birth date, height, a weigh-in and everyday activity; nothing is guessed (see [[Daily Target]]).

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
