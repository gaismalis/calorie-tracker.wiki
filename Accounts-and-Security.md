# Accounts and Security

## Registration (`/register`)

- Fields: **email** and **password** (min 8 characters).
- The email is trimmed and lowercased; duplicates are rejected with *"There is already an account with this email"*.
- The password is hashed with Symfony's `auto` hasher.
- After registering, the user is logged in, gets a **confirmation email** (see below), and goes to **Tell us about yourself** (see [[Profile]]) before the main page.

## Login (`/login`) and logout (`/logout`)

- Symfony `form_login` with CSRF protection.
- **Remember me** checkbox: stays logged in for 30 days.
- After login → dashboard. After logout → login page. Logging out of the app doesn't log you out of the [[Admin]] (separate login).

## Email confirmation

- At registration an email *"Confirm your email address"* is sent with a **signed link, valid 1 hour** (SymfonyCasts `verify-email-bundle`, route `/verify/email`).
- Until confirmed, the app shows a yellow banner: *"Please confirm your email address: we sent a link to …"* with **Send it again** (at most **once a minute**, `AccountMailer::RESEND_INTERVAL`).
- The link works **without being logged in** (e.g. opened on a phone). Invalid, expired or tampered links show an error; the address stays unconfirmed.
- Confirming only matters for the user's own sake for now (so password reset reaches them); nothing is blocked for unconfirmed users.
- Stored on the user: `verified` and `verification_sent_at`.

## Forgot password

1. **Forgot your password?** on the login page → `/reset-password` → enter your email.
2. The next page always says *"If an account exists for that address, we've sent a link…"*, so **nobody can find out which addresses are registered**.
3. The email *"Reset your password"* has a link **valid 1 hour, usable once**. At most **one link per account every 15 minutes**; extra requests send nothing (same page shown).
4. Opening the link moves the token **from the URL into the session** (so it can't leak via the browser's Referer header) → *"Choose a new password"* (min 8 characters, typed twice).
5. After saving: *"Your password has been changed. You can log in now."* Resetting via email also **confirms the email address**.

Implementation: SymfonyCasts `reset-password-bundle` (`config/packages/reset_password.yaml`: `lifetime: 3600`, `throttle_limit: 900`), table `reset_password_request` (only a hash of the token is stored), `App\Controller\ResetPasswordController`.

## Sending email

- `App\Account\AccountMailer` builds both emails (`templates/emails/`). They're sent through **Messenger**, so the **worker must run** (`make start` / `make worker`).
- **Links must be built during the web request** (or come from `DEFAULT_URI`): the worker renders the email later, with no request to take the host from. That's why the reset link is generated in `AccountMailer`, not in the Twig template.
- Settings: `MAILER_DSN` (where mail goes), `MAILER_FROM` (sender, default `Calorie Tracker <noreply@calorie-tracker.local>`), `DEFAULT_URI` (the app's public address).
- **Development:** all mail goes to **Mailpit**, an inbox that catches everything: **http://127.0.0.1:8025**. Nothing leaves your machine.
- **Tests:** `MAILER_DSN=null://null`; emails are checked with Symfony's mailer assertions (`assertQueuedEmailCount`, `getMailerMessage`).
- **Production:** **Mailgun** via its API (`symfony/mailgun-mailer`): `MAILER_DSN=mailgun+api://KEY:DOMAIN@default?region=eu`, `MAILER_FROM` on that domain, `DEFAULT_URI` = the public URL. Details in [[Deployment]] → Email.

## Access rules

| Path | Access |
|---|---|
| `/login`, `/register` | Public |
| `/reset-password/**`, `/verify/email` | Public (forgot password, confirmation link) |
| `/admin/login` | Public (admin login) |
| `/admin/**` | Admins only (`ROLE_ADMIN`), **separate login**, see [[Admin]] |
| everything else | Logged-in users (`ROLE_USER`) |

Anonymous users are redirected to `/login`.

## Data isolation

Users only ever see and delete their **own** meals. Someone else's meal ID returns 404.

## CSRF

- Login uses Symfony's stateless CSRF token (`authenticate`).
- Logging a meal (`meal_create`) and deleting one (`meal_delete_{id}`) use session CSRF tokens. Invalid token → 403.
