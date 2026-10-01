# TODO

- **Save meals instantly, show a quick estimate the user can adjust, and fall back to background estimation with retries.**
  1. Store the meal the user typed right away.
  2. Wait for the AI response for **at most 5 s**.
  3. **Response within 5 s:** show the user what we suggest, meaning each food item with its **amount in grams**. The user can **adjust the grams**, and kcal and macros are then **recalculated**.
  4. **No response within 5 s, or it failed:** keep estimating in the background. Retry automatically after **10 s**, then **1 min**, then **10 min**. If it has failed **3 times**, mark the meal as **failed** and give the user a **Retry** option (allowed at most once per hour).
