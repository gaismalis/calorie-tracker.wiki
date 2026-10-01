# Admin

Back office at **`/admin`**, built with **EasyAdmin 5**. Only users with `ROLE_ADMIN` can open it; everyone else gets **403** (anonymous users are sent to login). Admins see an **Admin** link in the top menu.

## Becoming an admin

There's no admin UI for the first admin, so use the console:

```bash
php bin/console app:user:admin you@example.com            # grant
php bin/console app:user:admin you@example.com --revoke   # take away
```

After that, admins can also grant or revoke admin for others on a user's edit page.

## Pages

| Page | What you can do |
|---|---|
| **Overview** | Counts: users, meals logged, meals **waiting for the AI**, meals that **failed**, weigh-ins. If meals are waiting, a hint to check that the worker (`make worker`) is running. |
| **Users** | List (newest first), search by email, filter by registration date / timezone, detail with profile data. **Edit = roles only** (profile data belongs to the user). No "new user": people register themselves. You can't delete **your own** account (the button is hidden and the server refuses). Deleting a user deletes their meals and weights. |
| **Meals** | **Read-only.** List newest first with user, time, what they typed, status badge (estimated / pending / failed), kcal, model. Filters: user, status, date, model. Search: text, user email, model. The detail page shows macros, **every item with grams, kcal, P/C/F and the AI's assumption**, attempts, last attempt and **last error**. Use it to see why an estimate failed or looks wrong. Delete is allowed. |
| **Weights** | **Read-only** list with filters (user, date, weight). Delete is allowed, for obviously wrong entries. |

All admin times are in **UTC** (labelled), not in the user's timezone.

## Code

| File | Purpose |
|---|---|
| `src/Controller/Admin/DashboardController.php` | `#[AdminDashboard(routePath: '/admin', routeName: 'admin')]`, overview and menu |
| `src/Controller/Admin/UserCrudController.php` | Users |
| `src/Controller/Admin/MealEntryCrudController.php` | Meals; items via `templates/admin/field/meal_items.html.twig` |
| `src/Controller/Admin/WeightEntryCrudController.php` | Weights |
| `src/Command/UserAdminCommand.php` | `app:user:admin` |
| `config/packages/security.yaml` | `^/admin` → `ROLE_ADMIN` (this protects every admin URL, not only the menu) |

**EasyAdmin 5 differs from version 4**, and most examples online are for 4. The installed package ships an up-to-date guide at `vendor/easycorp/easyadmin-bundle/skills/easyadmin/SKILL.md`, with `references/api.md` listing every method that exists. Examples: `MenuItem::linkTo(XCrudController::class, 'Label', 'icon')` instead of `linkToCrud()`, and custom page templates use the `content_title` / `main` blocks.

Tests: `tests/Functional/Admin/AdminTest.php`, `tests/Integration/UserAdminCommandTest.php`.
