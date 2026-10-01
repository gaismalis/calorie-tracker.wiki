# Admin

Back office at **`/admin`**, built with **EasyAdmin 5**. The app and the admin **don't link to each other**: open `/admin` (or `/admin/login`) directly.

## Login: separate from the app

The admin has its **own login** at `/admin/login` (its own Symfony firewall `admin`):

- Anyone who isn't logged into the admin, including people logged into the app, gets the **admin login screen**, never an error page.
- **Only admins can log in there.** Others see *"This account doesn't have admin access."* (`App\Security\AdminUserChecker`).
- Admins use the same email and password as in the app but log in **separately**. Logging out of the admin (user menu → Sign out, `/admin/logout`) keeps you logged into the app, and the other way round. Both logins share one PHP session, so both firewalls use `invalidate_session: false` on logout.
- The admin login form uses a **session CSRF token** (`admin_authenticate`). The app's login uses a stateless token that needs the app's JavaScript, which EasyAdmin's login page doesn't load.

## Becoming an admin

There's no admin UI for the first admin, so use the console:

```bash
php bin/console app:user:admin you@example.com            # grant
php bin/console app:user:admin you@example.com --revoke   # take away
```

After that, admins can also grant or revoke admin for others on a user's edit page.

A local-only account `admin` / `admin` exists in the dev database (created by hand, not in git). It works only on the admin login, because the app's login field requires an email address.

## Pages

The admin manages **users only**; meals and weights are the users' own business. `/admin` opens the user list.

| Page | What you can do |
|---|---|
| **Users** | List (newest first), search by email, filter by registration date / timezone, detail with profile data. **Edit = roles only** (profile data belongs to the user). No "new user": people register themselves. You can't delete **your own** account (the button is hidden and the server refuses). Deleting a user deletes their meals and weights. |

All admin times are in **UTC** (labelled), not in the user's timezone.

## Code

| File | Purpose |
|---|---|
| `src/Controller/Admin/DashboardController.php` | `#[AdminDashboard(routePath: '/admin', routeName: 'admin')]`, menu; `/admin` redirects to the user list |
| `src/Controller/Admin/UserCrudController.php` | Users |
| `src/Command/UserAdminCommand.php` | `app:user:admin` |
| `src/Controller/Admin/AdminSecurityController.php` | `/admin/login`, `/admin/logout` |
| `src/Security/AdminUserChecker.php` | Rejects non-admins at admin login |
| `config/packages/security.yaml` | `admin` firewall for `^/admin`; access control `^/admin` → `ROLE_ADMIN` (protects every admin URL, not only the menu) |

**EasyAdmin 5 differs from version 4**, and most examples online are for 4. The installed package ships an up-to-date guide at `vendor/easycorp/easyadmin-bundle/skills/easyadmin/SKILL.md`, with `references/api.md` listing every method that exists. Examples: `MenuItem::linkTo(XCrudController::class, 'Label', 'icon')` instead of `linkToCrud()`, and custom page templates use the `content_title` / `main` blocks, and sidebar labels are `.ea-sidebar-item-label`.

Tests: `tests/Functional/Admin/AdminTest.php`, `tests/Integration/UserAdminCommandTest.php`.
