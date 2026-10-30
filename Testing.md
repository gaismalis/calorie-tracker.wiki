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

`phpunit.dist.xml` sets `memory_limit` to 512M: the whole suite (with the photo upload tests) needs a bit more than PHP's default 128M and otherwise stops with *Allowed memory size … exhausted* in `MealLoggingTest`.

## Layout

| Folder | What | Notes |
|---|---|---|
| `tests/Unit/` | Plain PHPUnit tests, no kernel | `GeminiNutritionEstimatorTest` uses `MockHttpClient`, so there are **no real API calls** |
| `tests/Integration/` | `KernelTestCase` service tests with the real container and test DB | `MealEstimationTest`: retry schedule, manual retry rules |
| `tests/Functional/` | `WebTestCase` HTTP tests against the real app and test DB | `AuthTest`, `MealLoggingTest`, `ProfileTest`, `WeightLogTest` |
| `tests/Support/` | Test helpers | `FakeNutritionEstimator` |

## Database isolation

`dama/doctrine-test-bundle` wraps every test in a transaction that is rolled back afterwards, so tests don't see each other's data and need no cleanup.

## Controlling the AI in tests

Exercise has its own fake: `App\Tests\Support\FakeExerciseEstimator` (`willReturn()`, `willFail()`, `$calls` with description, weight and time limit).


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

## Background jobs (Messenger)

In `test`, the `async` transport is `in-memory://`, so nothing is processed automatically. Inspect what was queued:

```php
$transport = static::getContainer()->get('messenger.transport.async');
$envelope = $transport->getSent()[0];
$envelope->last(DelayStamp::class)->getDelay(); // e.g. 10000 ms
```

Run a queued job yourself by calling the handler or `MealEstimation::runScheduledAttempt($id)`.

**Gotcha:** between two requests in one test, Symfony **resets services**. That empties the in-memory transport and clears Doctrine's identity map. Check the queue *before* `followRedirect()`, and re-fetch entities (`$em->find(...)`) instead of reusing objects from before a request.

## Time

Code that depends on "now" or waits uses `Psr\Clock\ClockInterface`. In tests:

- unit tests: pass a `Symfony\Component\Clock\MockClock`; `sleep()` advances it instantly;
- kernel tests: `use ClockSensitiveTrait;` then `static::mockTime('2026-10-01 12:00:00')` / `static::mockTime('+1 hour')`.
