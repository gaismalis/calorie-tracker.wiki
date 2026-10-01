# Daily Target

The dashboard shows how much you've eaten today against an estimate of what you burn per day:

> **1 450** of ~2 759 kcal · **1 309** left

plus a progress bar. If you're above the estimate, it shows **"… over"** instead.

## How it's calculated (for now)

`App\Energy\EnergyCalculator`. This is a **formula estimate** used until there's enough weight history for the adaptive version.

1. **BMR** (calories burned at rest), using the **Mifflin-St Jeor** formula, rounded:
   - Male: `10 × weight kg + 6.25 × height cm − 5 × age + 5`
   - Female: `10 × weight kg + 6.25 × height cm − 5 × age − 161`
2. **Daily burn (TDEE)** = BMR × activity multiplier, rounded:

| Activity level | Multiplier |
|---|---|
| Sedentary (desk job, little exercise) | 1.2 |
| Light (exercise 1–3 days/week) | 1.375 |
| Moderate (exercise 3–5 days/week) | 1.55 |
| Active (exercise 6–7 days/week) | 1.725 |
| Very active (physical job or training twice a day) | 1.9 |

Inputs come from the [[Profile]] (sex, birth date, height, activity level) and the **latest** entry in the [[Weight Log]].

Example: male, 30 years, 180 cm, 80 kg, moderate → BMR 1 780 → **~2 759 kcal/day**.

## Missing data

If something is missing, the dashboard shows a message instead of the target, e.g.:

> To see your daily calorie target, add your height and activity level in your profile and log your weight.

## The target is maintenance

The number is an estimate of what keeps your weight **stable**. There are no goals (lose or gain X kg) yet.

## Next: adaptive estimate

Formulas can be off by ±10–15% for an individual. The plan is to replace this with an estimate from **your own data**: over 2–4 weeks,

```
TDEE ≈ average daily intake − (change in trend weight kg × 7700) / days
```

using a smoothed weight trend. Consistent logging errors largely cancel out (if you always under-report by 10%, the computed TDEE is also ~10% low, so the targets still work).
