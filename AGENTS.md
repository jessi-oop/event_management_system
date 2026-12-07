# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, Cursor, etc.) working in this repository.
`CLAUDE.md` imports this file, so this is the single source of truth. Keep it short and current.

## What this project is

An event management web app. Portfolio piece first, built so it can grow into a multi-tenant SaaS later.

Three roles:

| Role | Can do |
|---|---|
| `admin` | Everything, system-wide: manage users and roles, all events, categories. |
| `organizer` | Create events, and read/update/delete **only their own** events. See who registered for their events. |
| `attendee` | Browse and search published events, register and cancel their own registrations. |

New sign-ups are `attendee`. Only an admin can promote a user to `organizer` or `admin`.

Read these before doing feature work:

- `docs/ARCHITECTURE.md` for the schema, folder layout, authorization model and conventions.
- `docs/PLAN.md` for the phased roadmap. Work through it in order and tick off tasks as you finish them.
- `docs/CI.md` for what GitHub Actions checks on every PR. Keep `ci.yml` in step with the commands below.
- `docs/devlog/` for what was built in each phase and why. Read the latest entry to catch up.

## Stack

- **Backend:** Laravel 13 on PHP 8.3+, Eloquent ORM, migrations for every schema change.
- **Auth:** the Laravel React starter kit's built-in auth (Laravel Fortify). Do not hand-roll auth.
- **Frontend:** Inertia.js v3 + React 19 + TypeScript, Tailwind CSS v4, shadcn/ui-style components from the starter kit.
- **Routes in TS:** Laravel Wayfinder (typed route helpers). Never hard-code URLs in React.
- **Database:** PostgreSQL 18 everywhere: local dev (installed on the owner's everyday Ubuntu laptop, on `localhost`; see `docs/POSTGRES_SETUP.md`), tests, CI and production. Eloquent uses the `pgsql` connection. Tests use a separate `ems_testing` database.
- **Tests:** Pest (feature tests first). **Quality:** Pint (PHP format), Larastan (static analysis), `tsc` and the kit's JS linter.

> State at the time of writing: the repo still holds the old plain-PHP version. Phase 1 in `docs/PLAN.md` replaces it with the Laravel app. Until Phase 1 is merged, the commands below will not work.

## Commands

```bash
composer run dev            # serves app, queue, logs and Vite together
php artisan test            # full test suite (Pest)
php artisan test --filter=EventPolicy   # run one test or file
vendor/bin/pint             # format PHP (run before committing)
vendor/bin/phpstan analyse  # static analysis
npm run types:check         # TypeScript check
npm run check               # JS/TS lint + format check (npm run check:fix to fix)
php artisan migrate         # apply migrations
php artisan migrate:fresh --seed   # rebuild local DB with demo data
php artisan migrate:rollback       # undo the last batch
php artisan db:show                # check which database Eloquent is connected to
```

PostgreSQL must be running and reachable (see `docs/POSTGRES_SETUP.md`) for migrations and tests.

A task is done only when `php artisan test`, `vendor/bin/pint --test`, `vendor/bin/phpstan analyse` and `npm run types:check` all pass.

## Rules

### Database

- Every schema change is a **new migration**. Never edit a migration that has been merged to `main`; write a new one.
- Every migration must have a working `down()` so `migrate:rollback` works.
- Add foreign keys with `constrained()` and an explicit `cascadeOnDelete()` / `nullOnDelete()` / `restrictOnDelete()`.
- Each model gets a factory. Seeders use factories.
- Use backed PHP enums (`app/Enums`) for role and status columns, and cast them on the model.
- No raw SQL unless Eloquent or the query builder can't do it, and then always with bindings.
- Write for PostgreSQL: `jsonb` for JSON columns, `whereLike()` / `ILIKE` for case-insensitive search (Postgres `LIKE` is case-sensitive), `ipAddress()` for IPs. Don't assume MySQL behaviour such as case-insensitive comparisons or silent string truncation.
- Never run migrations or tests against the dev database with the `postgres` superuser. The app connects as its own `ems` role.

### Security

- All authorization goes through **Policies** (`app/Policies`), called with `$this->authorize()` or `Gate`. Never check `$user->role === ...` inside controllers or React.
- All input validation goes in **Form Requests** (`app/Http/Requests`). Controllers never call `$request->all()`; use `$request->validated()`.
- Models declare `$fillable`. Never fill `role`, `organizer_id` or `user_id` from request input; set them server-side.
- Never render user HTML with `dangerouslySetInnerHTML`.
- Only pass the fields a page needs to Inertia. Use API Resources or `->only()`; never send whole models with hidden data.
- Secrets live in `.env` only. Never commit `.env`, keys, or dumps.
- Registration for an event must run in a DB transaction with `lockForUpdate()` on the event to respect capacity.

### Architecture

- Controllers stay thin: authorize, validate, call an Action or the model, return an Inertia response or redirect.
- Business logic that is more than a few lines goes in a single-purpose class in `app/Actions` (for example `RegisterForEvent`).
- Use route model binding and resource controllers where they fit.
- Organizer-only and admin-only routes get their own route groups and prefixes (`/organizer/...`, `/admin/...`).
- Query scopes on models for reused filters (for example `Event::published()->upcoming()`).
- Avoid N+1 queries: eager-load with `with()`, and paginate lists.

### Frontend

- Pages live in `resources/js/pages`, shared components in `resources/js/components`, layouts in `resources/js/layouts`.
- Use the starter kit's existing UI components before adding new libraries.
- Forms use Inertia's `useForm` or `<Form>` and show server validation errors.
- Type every page's props. Shared types live in `resources/js/types`.
- Hide UI the user can't use, but never rely on that for security. The server's Policy is the real check.

### Logging

- Application logs: use `Log::` with a short message and an array of context. Never log passwords, tokens, or request bodies. See "Logging and auditing" in `docs/ARCHITECTURE.md`.
- Security-relevant or business-critical changes go through `AuditLogger::log()`. If you add such a change, add the audit call and a test for it.

### Tests

- Every new route gets a feature test covering: guest, attendee, organizer (owner and non-owner) and admin, where relevant.
- Every Policy gets tests for each role.
- Use factories and `RefreshDatabase`. Never depend on seeded data in tests.

## Git workflow

- Branch per task from `main`: `feat/<short-name>`, `fix/<short-name>`, `chore/<short-name>`.
- Small commits with clear messages in the imperative ("Add event registration policy").
- Open a pull request per phase or feature. Don't push straight to `main`.
- Run Pint and the tests before every commit.

## Dev log (required for every phase)

The owner of this repo is using it to learn. Before opening the PR that finishes a phase (or a sub-phase like 3a), write or update `docs/devlog/phase-NN-<name>.md` from `docs/devlog/_TEMPLATE.md`, and add a row to the index in `docs/devlog/README.md`. `/devlog` in Claude Code drafts it from the branch's diff.

- Explain **what was added and why**, in plain language, for someone learning Laravel.
- Give security, crucial logic, and architecture decisions their own sections, each pointing to the files (`path:line`) where it lives.
- For every decision, say what the alternatives were and why this one won.
- Be honest about shortcuts and known limits.
- Link the dev log from the PR description.

## When unsure

- Prefer Laravel's documented, conventional way over a custom one.
- If a requirement is ambiguous, write down the assumption in the PR description and pick the simpler option.
- If a change would alter the schema or roles described in `docs/ARCHITECTURE.md`, update that file in the same PR.
