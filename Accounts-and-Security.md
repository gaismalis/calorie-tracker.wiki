# Accounts and Security

## Registration (`/register`)

- Fields: **email** and **password** (min 8 characters).
- The email is trimmed and lowercased; duplicates are rejected with *"There is already an account with this email"*.
- The password is hashed with Symfony's `auto` hasher.
- After registering, the user is logged in and sent to the dashboard.
- There's no email verification yet.

## Login (`/login`) and logout (`/logout`)

- Symfony `form_login` with CSRF protection.
- **Remember me** checkbox: stays logged in for 30 days.
- After login → dashboard. After logout → login page. Logging out of the app doesn't log you out of the [[Admin]] (separate login).

## Access rules

| Path | Access |
|---|---|
| `/login`, `/register` | Public |
| `/admin/login` | Public (admin login) |
| `/admin/**` | Admins only (`ROLE_ADMIN`), **separate login**, see [[Admin]] |
| everything else | Logged-in users (`ROLE_USER`) |

Anonymous users are redirected to `/login`.

## Data isolation

Users only ever see and delete their **own** meals. Someone else's meal ID returns 404.

## CSRF

- Login uses Symfony's stateless CSRF token (`authenticate`).
- Logging a meal (`meal_create`) and deleting one (`meal_delete_{id}`) use session CSRF tokens. Invalid token → 403.
