# TODO

- **Save meals instantly and estimate them in the background, with retries.** Store the meal the user typed right away, then wait for the AI response. If estimation fails, retry automatically after a short delay: **10 s**, then **1 min**, then **10 min**. If it has failed **3 times**, mark the meal as **failed** and give the user a **Retry** option (allowed at most once per hour).
