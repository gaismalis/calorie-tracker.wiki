# Deployment

Production runs on **Railway** from the `main` branch: every push to `main` builds and deploys automatically.

Current URL: https://calorie-tracker-production-ee3c.up.railway.app

## How the container works

`Dockerfile` (repo root), which Railway picks up automatically:

- **FrankenPHP** image (PHP 8.4 + Caddy), extensions `pdo_pgsql intl opcache zip apcu`.
- Build: `composer install --no-dev`, `importmap:install` + `asset-map:compile` (CSS/JS), `cache:warmup`. No database is needed during the build (`server_version: '16'` in `doctrine.yaml`).
- Start (`docker/start.sh`):
  0. logs a short diagnosis: PHP version, whether `pdo_pgsql` is loaded, database scheme/host (never the password), and **stops with a clear message** if `DATABASE_URL` is missing, an unresolved `${{…}}` reference, or not a URL. It also logs the email service/domain and sender (never the key), with a warning if the sender is invalid
  1. `doctrine:migrations:migrate`: the database schema is updated on every deploy
  1b. `app:meal-items:categorize` in the background: food categories for older meal items (see [[Meal Logging]]); does nothing once all items have one
  2. **Messenger worker** in the background (AI retries, emails), restarted every hour / after 256 MB / after a crash
  3. FrankenPHP serving `public/` on **`$PORT`**, plain HTTP (Railway's proxy terminates HTTPS) (`docker/Caddyfile`)
- Logs: errors (and the app's own warnings, e.g. failed AI estimates) are written to stderr as JSON → Railway **Deployments → Logs**.
- In `prod`, Symfony trusts the proxy's `X-Forwarded-*` headers (`TRUSTED_PROXIES`), so links in emails are `https://…` and cookies are secure.

## Railway setup

**Services:** the app (from this GitHub repo) + a **PostgreSQL** database (*New → Database → PostgreSQL*).

**Networking:** *Settings → Networking → Generate Domain*. Leave the port to Railway: it sets `PORT` and the app listens on it. If the domain asks for a port, use the one shown in the deploy logs (Railway's `PORT`).

**Variables** (app service → *Variables*):

| Variable | Value | Notes |
|---|---|---|
| `APP_SECRET` | random 32+ characters | e.g. `openssl rand -hex 16`; never reuse the dev one |
| `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` | reference to the Railway Postgres service |
| `DEFAULT_URI` | `https://calorie-tracker-production-ee3c.up.railway.app` | the public URL, used for links in emails |
| `NUTRITION_PROVIDER` | `gemini` | `random` = fake numbers |
| `GEMINI_API_KEY` | your key | |
| `GEMINI_MODEL` | *(optional)* | default `gemini-3.5-flash-lite,gemini-3.5-flash` |
| `MAILER_DSN` | `mailgun+api://API_KEY:SENDING_DOMAIN@default?region=eu` | Mailgun via its web API (no SMTP ports needed). `region=eu` for EU accounts, `region=us` otherwise. `null://null` = **emails are discarded** |
| `MAILER_FROM` | `Calorie Tracker <noreply@SENDING_DOMAIN>` | must be on the Mailgun sending domain |

`APP_ENV=prod` is already set by the image.

## Email (Mailgun)

- Account → **API key** (a sending key is enough) → `API_KEY` in `MAILER_DSN`. Mark the variable **sealed**.
- **Sending domain:** until you own a domain, Mailgun gives a **sandbox domain** (`sandbox….mailgun.org`). It only delivers to **authorized recipients**: add each tester's address in Mailgun (*Sending → Domains → sandbox → Authorized recipients*); they must click a confirmation email from Mailgun. Everyone else gets nothing.
- **Own domain later:** add it in Mailgun, put the DNS records it shows (SPF, DKIM, MX/CNAME) at your registrar, wait for "verified", then switch `SENDING_DOMAIN` and `MAILER_FROM` to it.
- Check delivery in Mailgun → *Logs*. In the app's logs, sending failures appear as errors from the worker.

## Testing the image locally

```bash
docker build -t calorie-tracker-prod-test .
docker run --rm -p 127.0.0.1:8090:8090 -e PORT=8090 -e APP_SECRET=$(openssl rand -hex 16) \
  -e 'DATABASE_URL=postgresql://app:!ChangeMe!@host.docker.internal:5433/app?serverVersion=16&charset=utf8' \
  -e NUTRITION_PROVIDER=random -e MAILER_DSN=null://null calorie-tracker-prod-test
# → http://127.0.0.1:8090 ; afterwards: docker rmi calorie-tracker-prod-test
```

## Useful commands (Railway CLI)

- `railway logs`: live logs
- `railway ssh`: shell in the running container (e.g. `php bin/console app:user:admin you@example.com`)
- `railway connect`: `psql` into the production database

Changes made inside the container are lost on the next deploy; change things through git.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Build ✓, then *Deploy › Create container* fails: `The image "production-…railway-registry.com/…" could not be pulled from the registry` | Railway couldn't pull the image it just built from its own registry: a problem on Railway's side, not the app. The previous deployment keeps running. Open the failed deployment's **⋮ → Redeploy**; if it keeps failing, check status.railway.com |
| 404 with an empty page (server `railway-hikari`) | No healthy deployment: check *Deployments* → build/deploy logs; or the domain points to a different port than the app's `$PORT` |
| 500 on every page | Missing `APP_SECRET` or `DATABASE_URL`; check the logs |
| `could not find driver` during migrations | If the first log line says `pdo_pgsql: MISSING`: the image was built without the PostgreSQL driver (*Settings → Build → Builder* should be **Dockerfile**; `composer.json` also declares `ext-pdo_pgsql`). If it says `pdo_pgsql: yes`, the database URL is the problem: see the `DATABASE_URL` rows |
| `[start] ERROR: DATABASE_URL is not set` | Add `DATABASE_URL` on the **app** service (not the database service) |
| `[start] ERROR: DATABASE_URL is the unresolved text "${{…}}"` | The reference doesn't match a service name. In the app's *Variables*, retype the value: type `${{` and **pick the Postgres service and `DATABASE_URL` from the suggestions**. Revealing the value should show `postgresql://…railway.internal…`, not `${{…}}`. (Before this check existed, this case showed up as `could not find driver`) |
| `[start] ERROR: DATABASE_URL is set but is not a database URL` | The value isn't `postgresql://user:password@host:port/name` |
| Meals stay "Estimating…" or end as "Couldn't estimate" | Logs show `Estimation failed` with the AI's error (app warnings always reach the log in prod, `app_warnings` handler). The same error is stored per entry: Railway → Postgres → **Data** → `select id, raw_text, status, last_estimation_error from meal_entry order by id desc limit 5;`. Typical: `GEMINI_API_KEY is not set`, `HTTP 400: API key not valid`, `HTTP 403` (key from another Google project / billing), `HTTP 404` (bad `GEMINI_MODEL`: remove the variable to use the default) |
| No emails arrive | `MAILER_DSN` is `null://null` or the provider rejects `MAILER_FROM`. The deploy log shows `[start] mail via: …` and `[start] mail from: …` (with a WARNING if something is off), and the worker logs `Unable to send an email: …` |
| `Unable to send an email: Forbidden (code 401)` | Wrong Mailgun key, or the domain in `MAILER_DSN` doesn't exist in your account (e.g. a copied, cut-off `sandbox…` domain: `%E2%80%A6` in the logged URL is "…") |
| `from parameter is not a valid address (code 400)` | `MAILER_FROM` isn't a full address on the sending domain, e.g. still contains "…". Use `Name <postmaster@full-domain>` or just the address |
