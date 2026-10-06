# Getting Started

## Requirements

- PHP 8.4 with `pdo_pgsql` and `intl`
- Composer 2
- Docker (only for PostgreSQL)

## First run

```bash
git clone git@github.com:gaismalis/calorie-tracker.git
cd calorie-tracker
make setup     # composer install, start Postgres, run migrations, create test DB, create .env.local
make start     # Postgres + migrations + dev server on http://127.0.0.1:8000 + background worker
```

Open http://127.0.0.1:8000, register an account and log a meal. Stop the server with **Ctrl+C**.

Out of the box the app uses the **`random` fake provider**, so logging meals costs nothing and needs no API key. Entries it creates are marked **FAKE**. See [[Nutrition Providers]] for switching to a real AI.

## Make commands

| Command | What it does |
|---|---|
| `make setup` | First-time setup. Safe to re-run. Creates `.env.local` with `NUTRITION_PROVIDER=random` only if the file doesn't exist |
| `make start` | Starts Postgres, applies migrations, prints the active nutrition provider, runs the app **and the background worker**. Ctrl+C stops both |
| `make server` | Only the PHP dev server (Postgres must already be running) |
| `make worker` | Only the Messenger worker (`messenger:consume async -vv`), which runs background meal estimates and retries |
| `make db` / `make stop` | Start / stop Postgres, Adminer and Mailpit. `stop` keeps the data |
| `make migrate` | Apply pending migrations |
| `make test-db` | Create and migrate the test database |
| `make test` | Run the test suite |
| `make provider` | Show which nutrition provider is active (`random` or `gemini`) |
| `make help` | List commands |

Use another port with `make start PORT=8080`.

<details><summary>Without make</summary>

```bash
composer install
docker compose up -d --wait
php bin/console doctrine:migrations:migrate -n
php -S 127.0.0.1:8000 -t public
# in a second terminal:
php bin/console messenger:consume async -vv
```
</details>

**The worker loads the code once.** After changing PHP code that background jobs use, restart `make start` / `make worker`.

## Database

| | |
|---|---|
| Web UI (Adminer) | **http://127.0.0.1:8081** → System *PostgreSQL*, Server `database`, Username `app`, Password `!ChangeMe!`, Database `app` |
| Direct connection | `postgresql://app:!ChangeMe!@127.0.0.1:5433/app` (e.g. PhpStorm → Database → PostgreSQL) |
| Terminal | `docker compose exec database psql -U app -d app` |
| Test database | `app_test` (same server and user) |

**Email in development:** everything the app sends (confirmation, password reset) lands in **Mailpit** at **http://127.0.0.1:8025**. Nothing is really sent.

Adminer is like phpMyAdmin, but for PostgreSQL. phpMyAdmin itself only supports MySQL. It starts with `make db` / `make start`. Both Adminer and Postgres listen on `127.0.0.1` only, and the password is the local-development default.

## Docker isolation

The Compose project is explicitly named `calorie-tracker` (`compose.yaml`). It creates only:

| Resource | Name |
|---|---|
| Containers | `calorie-tracker-database-1` (postgres:16-alpine), `calorie-tracker-adminer-1` (adminer, port 8081), `calorie-tracker-mailer-1` (mailpit, ports 1025 SMTP and 8025 web) |
| Network | `calorie-tracker_default` |
| Volume | `calorie-tracker_database_data` |

Postgres is published on `127.0.0.1:5433`, not the default 5432, to avoid clashing with other local databases. `docker compose down -v` (run in this repo) removes exactly these things and nothing else.

## Configuration

Defaults live in `.env` (committed). Put **secrets and personal overrides in `.env.local`** (gitignored).

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | `postgresql://app:!ChangeMe!@127.0.0.1:5433/app` | Postgres connection |
| `NUTRITION_PROVIDER` | `random` | `random` (fake) or `gemini` |
| `GEMINI_API_KEY` | *(empty)* | Needed only when `NUTRITION_PROVIDER=gemini` |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite,gemini-3.5-flash` | Gemini models to try, in order (see [[Nutrition Providers]]) |
| `MAILER_DSN` | `smtp://127.0.0.1:1025` (Mailpit) | Where email goes; production: your email provider |
| `MAILER_FROM` | `Calorie Tracker <noreply@calorie-tracker.local>` | Sender of account emails |
| `DEFAULT_URI` | `http://127.0.0.1:8000` | The app's address, used for links in emails sent by the worker; production: the public URL |

