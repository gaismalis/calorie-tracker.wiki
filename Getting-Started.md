# Getting Started

## Requirements

- PHP 8.4 with `pdo_pgsql` and `intl`
- Composer 2
- Docker (only for PostgreSQL)

## First run

```bash
git clone git@github.com:gaismalis/calorie-tracker.git
cd calorie-tracker
composer install

# PostgreSQL 16 in Docker, reachable only from your machine at 127.0.0.1:5433
docker compose up -d --wait

php bin/console doctrine:migrations:migrate -n

# Dev web server
php -S 127.0.0.1:8000 -t public
```

Open http://127.0.0.1:8000, register an account and log a meal.

Out of the box the app uses the **`random` fake provider**, so logging meals costs nothing and needs no API key. Entries it creates are marked **FAKE**. See [[Nutrition Providers]] for switching to a real AI.

## Docker isolation

The Compose project is explicitly named `calorie-tracker` (`compose.yaml`). It creates only:

| Resource | Name |
|---|---|
| Container | `calorie-tracker-database-1` (postgres:16-alpine) |
| Network | `calorie-tracker_default` |
| Volume | `calorie-tracker_database_data` |

Postgres is published on `127.0.0.1:5433`, not the default 5432, to avoid clashing with other local databases. `docker compose down -v` (run in this repo) removes exactly these three things and nothing else.

## Configuration

Defaults live in `.env` (committed). Put **secrets and personal overrides in `.env.local`** (gitignored).

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | `postgresql://app:!ChangeMe!@127.0.0.1:5433/app` | Postgres connection |
| `NUTRITION_PROVIDER` | `random` | `random` (fake) or `gemini` |
| `GEMINI_API_KEY` | *(empty)* | Needed only when `NUTRITION_PROVIDER=gemini` |
| `GEMINI_MODEL` | `gemini-flash-latest` | Gemini model ID |
| `MAILER_DSN` | `null://null` | Email is not used yet |

## Known limitations

- "Today" on the dashboard uses the **server timezone**. A per-user timezone will come with the profile feature.
