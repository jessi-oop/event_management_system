# CI with GitHub Actions

The workflow lives in `.github/workflows/ci.yml`. It runs on every pull request, on every push to `main`, and by hand from the **Actions** tab ("Run workflow").

## What it runs

| Job | What it checks | Same check locally |
|---|---|---|
| Detect Laravel app | Whether the Laravel app exists yet. If not, the other jobs are skipped. | — |
| PHP lint & static analysis | Pint code style, Larastan | `vendor/bin/pint --test`, `vendor/bin/phpstan analyse` |
| Frontend lint, types & build | JS/TS lint and format, TypeScript, production build | `npm run check`, `npm run types:check`, `npm run build` |
| Tests (Pest) | The whole test suite on a PostgreSQL 18 service container | `php artisan test` |

The three main jobs run in parallel, so a style error doesn't hide a failing test.

The tests job starts a throwaway PostgreSQL 18 container (`services: postgres`) and points Laravel at it through the job's `env:` (`DB_CONNECTION=pgsql`, `DB_DATABASE=ems_testing`, and so on). Those environment variables win over `.env` and `phpunit.xml`, so CI never needs your real database or password. The container is deleted when the job ends.

## Before Phase 1

The repo still holds the old plain-PHP code, so only the detect job does work and the run shows a notice. That keeps `main` green while you set things up.

During Phase 1, the Laravel starter kit brings its own `.github/workflows/tests.yml`. **Delete it** after copying the scaffold in, so the same checks don't run twice. `ci.yml` already covers everything it does.

## Make CI required before merging (do this once)

1. Merge the PR that adds `ci.yml`, so GitHub knows the job names.
2. Go to the repo's **Settings → Rules → Rulesets → New ruleset → New branch ruleset**.
3. Name it `main`, set **Enforcement status** to Active, and under **Target branches** add the default branch.
4. Turn on:
   - **Restrict deletions** and **Block force pushes**.
   - **Require a pull request before merging** (0 required approvals is fine when you work alone).
   - **Require status checks to pass**, then add `PHP lint & static analysis`, `Frontend lint, types & build` and `Tests (Pest)`. They show in the search box after they've run once, so add them after Phase 1's first PR run.
5. Save.

Skipped jobs count as passing, so requiring them before Phase 1 won't block you.

## Keeping it fast and safe

- `concurrency` cancels an older run when you push again to the same branch.
- `permissions: contents: read` means the workflow's token can't write to the repo.
- Third-party actions are pinned to a commit SHA (with the version in a comment), the same way the Laravel starter kit does it, so a moved tag can't change what runs. Dependabot can keep them updated: see `.github/dependabot.yml`.

## When a check fails

Open the PR's **Checks** tab, expand the red step and read the first error. Then run the same command from the table above locally, fix it, and push. To have Claude do it in Orca, paste the error and ask it to fix the failing check.
