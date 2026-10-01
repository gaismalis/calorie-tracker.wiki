# Testing

**Rule: every feature must be covered by tests.**

## Running

```bash
# once: create the test database (app_test) and its schema
php bin/console doctrine:database:create --env=test --if-not-exists
php bin/console doctrine:migrations:migrate -n --env=test

# run everything
php bin/phpunit

# one class or test
php bin/phpunit --filter MealLoggingTest
```

Postgres must be running (`docker compose up -d`).

## Layout

| Folder | What | Notes |
|---|---|---|
| `tests/Unit/` | Plain PHPUnit tests, no kernel | `GeminiNutritionEstimatorTest` uses `MockHttpClient`, so there are **no real API calls** |
| `tests/Functional/` | `WebTestCase` HTTP tests against the real app and test DB | `AuthTest`, `MealLoggingTest` |
| `tests/Support/` | Test helpers | `FakeNutritionEstimator` |

## Database isolation

`dama/doctrine-test-bundle` wraps every test in a transaction that is rolled back afterwards, so tests don't see each other's data and need no cleanup.

## Controlling the AI in tests

In the `test` environment, `NutritionEstimator` is replaced by `App\Tests\Support\FakeNutritionEstimator` (`config/services.yaml`, `when@test`). This is separate from the `random` dev provider so tests can control exact results:

```php
$this->client->disableReboot(); // keep the same fake instance across requests

$estimator = static::getContainer()->get(NutritionEstimator::class);
$estimator->willReturn(new MealEstimate([new EstimatedItem('Rice', 100, 130, 3, 28, 0)], 'test'));
// or
$estimator->willFail('HTTP 429: Quota exceeded');

// afterwards: what descriptions were sent to the "AI"
$estimator->received;
```

`disableReboot()` is required. Without it, BrowserKit reboots the kernel between requests and the queued result is lost.

Log users in with `$client->loginUser($user)` rather than through the form, except in tests that check login itself.
