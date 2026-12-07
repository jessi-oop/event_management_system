# Plan

Work through the phases in order. One branch and one pull request per phase (or per bullet group if a phase gets big). Tick each box in the same commit that finishes it.

The design these tasks build is in `docs/ARCHITECTURE.md`.

---

## Phase 0: Local setup (done by hand, once)

Prerequisites on your machine: PHP 8.3+ with the `pgsql` extension, Composer, Node 22+, Git, and the Laravel installer (`composer global require laravel/installer`). On Mac or Windows, [Laravel Herd](https://herd.laravel.com) installs PHP, Composer and the installer in one go.

- [ ] Set up PostgreSQL 18 on the Ubuntu laptop, with the `ems` and `ems_testing` databases: follow `docs/POSTGRES_SETUP.md`.

```bash
git clone https://github.com/jessi-oop/event_management_system.git
cd event_management_system
```

Then open the folder in Orca and start Claude Code there.

CI (`.github/workflows/ci.yml`) is already in place. It skips its checks until the Laravel app exists. Set up the `main` branch ruleset now, as described in `docs/CI.md`.

---

## Phase 1: Replace the plain-PHP app with Laravel

Branch: `chore/laravel-foundation`

- [ ] Scaffold a fresh app **outside** the repo, so it doesn't overwrite `AGENTS.md`, `CLAUDE.md`, `docs/` or `.claude/`:
  ```bash
  cd ..
  laravel new ems-scaffold
  # choose: React starter kit, Laravel's built-in authentication, Pest, PostgreSQL
  # say NO when it offers to run the default migrations (we configure .env first)
  # say NO to Laravel Boost here; it's installed after the copy below
  cd event_management_system
  ```
- [ ] Remove the old plain-PHP code and its `.gitignore` (it ignores files Laravel needs, like `config/*.php`, `composer.lock` and `phpunit.xml`). It stays in git history.
  ```bash
  git rm -r admin app auth dashboard events includes public .gitignore
  ```
- [ ] Copy the scaffold in without touching the steering files, then delete it:
  ```bash
  rsync -a --exclude .git --exclude README.md ../ems-scaffold/ ./
  rm -rf ../ems-scaffold
  ```
  (On Windows without rsync: copy everything except `.git` and `README.md` from `ems-scaffold` in Explorer.)
- [ ] Point Eloquent at Postgres. In `.env` **and** `.env.example` (without the real password):
  ```dotenv
  DB_CONNECTION=pgsql
  DB_HOST=127.0.0.1        # or the laptop's Tailscale IP when coding from another machine
  DB_PORT=5432
  DB_DATABASE=ems
  DB_USERNAME=ems
  DB_PASSWORD=             # real password only in .env
  ```
  In `phpunit.xml`, replace the SQLite lines (`DB_CONNECTION=sqlite`, `DB_DATABASE=:memory:`) with `<env name="DB_CONNECTION" value="pgsql"/>` and `<env name="DB_DATABASE" value="ems_testing"/>`, so tests never touch the dev database.
- [ ] `composer install && npm install && php artisan key:generate && php artisan migrate`. Check with `php artisan db:show` that it says PostgreSQL. Then `composer run dev` and check register, login and logout in the browser.
- [ ] Install Laravel Boost so Claude gets Laravel docs search and schema tools over MCP. Boost only edits its own block inside `CLAUDE.md` / `AGENTS.md`, so our rules stay:
  ```bash
  composer require laravel/boost --dev
  php artisan boost:install   # pick Claude Code and Codex/AGENTS.md
  ```
- [ ] Add Larastan config (`phpstan.neon`, level 6 to start) if the kit didn't add one, and make `vendor/bin/phpstan analyse` pass.
- [ ] Delete the starter kit's `.github/workflows/tests.yml` (our `ci.yml` already runs the same checks, see `docs/CI.md`). Push and check that all CI jobs run and pass instead of being skipped.
- [ ] Add the three CI jobs as required status checks in the `main` ruleset (steps in `docs/CI.md`).
- [ ] Logging setup: `LOG_STACK=daily` and `LOG_DAILY_DAYS=14` in `.env.example`; `AssignRequestId` middleware that adds `request_id` and `user_id` to the `Context` facade and returns an `X-Request-Id` header. Feature test that the header is present.
- [ ] Rewrite `README.md`: what the app is, stack, setup steps, demo accounts.
- [ ] Write the dev log: `docs/devlog/phase-01-laravel-foundation.md` (see `docs/devlog/README.md`).
- [ ] Open PR, check CI is green, merge.

**Done when:** a fresh clone can follow the README to a running app with working auth, and CI is green.

---

## Phase 2: Schema, roles and authorization

Branch: `feat/schema-and-roles`

- [ ] Enums: `UserRole`, `EventStatus`, `RegistrationStatus` in `app/Enums`.
- [ ] Migration: add `role` to `users` (default `attendee`, indexed). Cast it on `User`. Add `isAdmin()` / `isOrganizer()` helpers.
- [ ] Migrations: `categories`, `events` (soft deletes), `event_registrations` with the columns, foreign keys and indexes in `ARCHITECTURE.md`.
- [ ] Models `Category`, `Event`, `EventRegistration` with `$fillable`, casts, relationships and scopes (`published`, `upcoming`, `ownedBy`, `search`).
- [ ] Factories for all models, with states (`Event::factory()->published()`, `->draft()`, `->past()`, `->full()`; `User::factory()->admin()`, `->organizer()`).
- [ ] `DatabaseSeeder`: one admin, two organizers, ten attendees, eight categories, about twenty events across states, and some registrations. Known demo logins (`admin@example.com` / `password`, etc.) listed in the README.
- [ ] `Gate::before` for admins. Policies: `EventPolicy`, `EventRegistrationPolicy`, `CategoryPolicy`, `UserPolicy`.
- [ ] Audit log: `audit_logs` migration, `AuditLog` model (Prunable, 365 days), `AuditLogger` service, `LogAuthenticationEvents` listener, daily `model:prune` in the scheduler.
- [ ] Pest tests: every policy method for every role (dataset-driven), model scopes, and that login / failed login / lockout write audit rows without the password.
- [ ] Check `php artisan migrate:fresh --seed` then `php artisan migrate:rollback --step=4` both work on Postgres. Inspect the tables with `php artisan db:table events` or a GUI (DBeaver, TablePlus).

- [ ] Write the dev log: `docs/devlog/phase-02-schema-and-roles.md`.

**Done when:** schema migrates and rolls back cleanly, seeds give a usable demo, and policy tests pass.

---

## Phase 3: Event features

Split into PRs if it gets big.

### 3a. Public browsing (`feat/browse-events`)
- [ ] `GET /events`: published upcoming events, search box, category filter, pagination, query string kept in the URL.
- [ ] `GET /events/{slug}`: details page with organizer, date/time, venue or online badge, spots left.
- [ ] Event cards and an empty state. Link from the welcome page and nav.
- [ ] Feature tests: guests see published only, drafts 404 for others, search and filter work.

### 3b. Organizer event management (`feat/organizer-events`)
- [ ] `StoreEventRequest` / `UpdateEventRequest` (dates in future, `ends_at` after `starts_at`, capacity ≥ 1 or empty, `online_url` required when online, image rules).
- [ ] `Organizer\EventController` resource: list own events, create, edit, delete (soft), publish and cancel actions.
- [ ] Cover image upload to the `public` disk (`php artisan storage:link`).
- [ ] React pages with a shared `EventForm` component and server-side error display.
- [ ] Audit `event.created`, `event.updated`, `event.published`, `event.cancelled`, `event.deleted`.
- [ ] Feature tests: organizer CRUD on own events, 403 on others' events, attendee 403 on all of it, and audit rows written.

### 3c. Registrations (`feat/registrations`)
- [ ] `RegisterForEvent` action: transaction + `lockForUpdate()`, checks status, start date, capacity and duplicates. `CancelRegistration` action.
- [ ] Register / cancel buttons on the details page with the right state (registered, full, past, cancelled).
- [ ] Dashboard: attendees see "My upcoming events". Organizers see their events with registration counts.
- [ ] Organizer attendee list per event.
- [ ] Throttle the registration routes.
- [ ] Audit `registration.created` and `registration.cancelled` inside the action's transaction.
- [ ] Feature tests: capacity can't be exceeded, no double registration, can't register for draft/past/cancelled events, cancel then re-register works.

### 3d. Admin panel (`feat/admin-panel`)
- [ ] `/admin/users`: list, search, change role (not your own).
- [ ] `/admin/events`: list all events with filters, soft-delete any event.
- [ ] `/admin/categories`: create, rename, delete.
- [ ] `/admin/audit-logs`: read-only, paginated, filter by user, action and date range.
- [ ] Audit `user.role_changed` (with from/to) and `category.*` changes.
- [ ] Admin section in the sidebar, only shown to admins.
- [ ] Feature tests: non-admins get 403 on every admin route.

- [ ] Write the dev log: `docs/devlog/phase-03-event-features.md` (one file for the phase, a section per sub-PR).

**Done when:** all three roles can do everything in the roles table in `AGENTS.md`, and nothing more.

---

## Phase 4: Portfolio polish

- [ ] Queued email notification on registration and on event cancellation (use the `log` mail driver locally).
- [ ] Responsive and dark-mode check on every page. Loading and empty states.
- [ ] Tests for edge cases found while building. Aim for every controller action covered.
- [ ] Deploy a live demo (for example Laravel Cloud or a small VPS with Forge), with seeded demo accounts.
- [ ] README: screenshots or a short GIF, live demo link, architecture summary, "what I'd build next" (the SaaS list in `ARCHITECTURE.md`).
- [ ] Write the dev log: `docs/devlog/phase-04-polish.md`.

---

## Later: SaaS

See "Later, for the SaaS step" in `ARCHITECTURE.md`. Plan it as its own set of phases once Phase 4 is done.
