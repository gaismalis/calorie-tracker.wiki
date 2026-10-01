# Daily Target

The dashboard shows how much you've eaten today against an estimate of what you burn per day:

> **1 450** of ~2 759 kcal · **1 309** left

plus a progress bar. If you're above the estimate, it shows **"… over"** instead.

## Two ways to estimate what you burn

The dashboard uses the **best available** estimate (`EnergyCalculator` → `EnergyEstimate::getTdee()`):

1. **From your own data** (adaptive), once there's enough history, even without a complete profile.
2. Otherwise the **formula** estimate from your profile.

The text under the bar says which one is shown:

- Adaptive: *"~2 650 kcal/day is what you actually burn, calculated from your last 27 days: you ate ~2 400 kcal/day and your weight trend went down 0.9 kg. (The formula estimate was ~2 760.)"*
- Formula: *"~2 759 kcal/day is a formula estimate of what you burn (maintenance)."* plus how long until the adaptive estimate is available:
  - *"Keep logging your weight: in 11 more days we can calculate it from your own data."*
  - *"Log your meals on 4 more days to get an estimate from your own data."*
  - *"Your logged meals (~900 kcal/day) and weight don't add up yet, so we're not using them. Make sure you log everything you eat."*

## Adaptive estimate (from your own data)

`App\Energy\AdaptiveTdeeCalculator`, based on energy balance:

```
TDEE ≈ average daily intake − (trend weight change kg × 7700 kcal/kg) / days
```

| Rule | Value | Why |
|---|---|---|
| Window | last **28** days, **today excluded** (it isn't over yet) | recent enough to follow changes, long enough to average out noise |
| Weight change | **trend** on the first day of the window (or first weigh-in) → trend on the last weigh-in, at most yesterday | trend ignores water swings, see [[Weight Log]] |
| Minimum history | **14 days** between first and last weigh-in | shorter periods are dominated by water weight |
| Intake | average kcal on days **with estimated meals**, from the window start up to the day before the last weigh-in | a morning weigh-in reflects the food of the days before it |
| Days without meals | **left out** of the average, not counted as 0 kcal | a forgotten day is unknown, not a fast |
| Minimum logging | meals on **≥ 60 %** of the days in the window | |
| Plausible range | **1 000–6 000** kcal/day; anything else is ignored (*"don't add up"*) | usually means meals weren't logged |
| 7 700 kcal | ≈ energy in 1 kg of body fat | standard approximation |

**Why imprecise logging still works:** if you always under-report by ~10 %, the result is also ~10 % low. That's exactly the logged intake that keeps your weight stable, so following it works as long as you log the same way.

Example: 27 days, you ate ~2 000 kcal/day and the trend went down 1.5 kg → `2 000 + 1.5 × 7 700 / 27` ≈ **2 428 kcal/day**.

## Formula estimate

`App\Energy\EnergyCalculator`. Used until there's enough data for the adaptive estimate.

1. **BMR** (calories burned at rest), using the **Mifflin-St Jeor** formula, rounded:
   - Male: `10 × weight kg + 6.25 × height cm − 5 × age + 5`
   - Female: `10 × weight kg + 6.25 × height cm − 5 × age − 161`
2. **Daily burn** = BMR × activity multiplier, rounded:

| Activity level | Multiplier |
|---|---|
| Sedentary (desk job, little exercise) | 1.2 |
| Light (exercise 1–3 days/week) | 1.375 |
| Moderate (exercise 3–5 days/week) | 1.55 |
| Active (exercise 6–7 days/week) | 1.725 |
| Very active (physical job or training twice a day) | 1.9 |

Inputs come from the [[Profile]] (sex, birth date, height, activity level) and the **latest** entry in the [[Weight Log]].

Example: male, 30 years, 180 cm, 80 kg, moderate → BMR 1 780 → **~2 759 kcal/day**.

If something is missing and there's no adaptive estimate either, the dashboard says what to add, e.g. *"To see your daily calorie target, add your height and activity level in your profile and log your weight."*

## Weekly goal → daily target

Both estimates above are **maintenance**: what keeps your weight stable. The dashboard target also includes your **weekly goal** from the [[Profile]]:

```
target = daily burn + weekly goal kg × 7700 / 7
```

| Weekly goal | Per day |
|---|---|
| Lose 1 kg | −1 100 kcal |
| Lose 0.75 kg | −825 kcal |
| Lose 0.5 kg | −550 kcal |
| Lose 0.25 kg | −275 kcal |
| Keep my weight (default) | 0 |
| Gain 0.25 kg | +275 kcal |
| Gain 0.5 kg | +550 kcal |

- **Safety floor:** the target is never below **1 200 kcal/day**. When the floor applies, the dashboard says *"Limited to 1200 kcal/day: eating less than that isn't safe without medical supervision."*
- The dashboard explains the target, e.g. *"Goal: lose 0.5 kg/week, so ~550 kcal/day below the ~2507 you burn."* Without a goal: *"Goal: keep your weight. Set a goal"*.
- The bar and "left / over" compare today's intake with the **target**.

Code: `EnergyEstimate::targetFor()` and `EnergyEstimate::dailyAdjustment()`.

**The adaptive estimate keeps working while you diet:** it measures what you actually burn from intake and trend, so when your body adapts to eating less, the target follows.
