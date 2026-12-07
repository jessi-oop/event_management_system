# Phase 0: Foundations

**Dates:** 2026-12-07 · **PRs:** #1, #2, and the PR that added this dev log · **Branch:** `claude/project-thread-jck6nc`

## Summary

No app code yet. This phase set the direction: the stack, the database design, the rules any AI agent must follow in this repo, CI that runs on every PR, and this dev log. The old plain-PHP code is still in place until Phase 1 replaces it.

## What was added

| Area | Files | What it does |
|---|---|---|
| Agent rules | `AGENTS.md`, `CLAUDE.md`, `.claude/` | Rules for Claude Code and other agents: stack, commands, security and architecture rules, `/next-task` and `/devlog` commands |
| Design | `docs/ARCHITECTURE.md` | Schema, roles and permissions, folder layout, routes, logging, security checklist |
| Roadmap | `docs/PLAN.md` | Phase-by-phase checklist |
| CI | `.github/workflows/ci.yml`, `.github/dependabot.yml`, `docs/CI.md` | Lint, static analysis, type check, build and tests on every PR |
| Dev log | `docs/devlog/` | This learning record |

## Security

Nothing runs yet, so these are decisions about how security will work.

### Rules that stop the most common web app mistakes
- **What it does:** `AGENTS.md` requires Policies for every permission check, Form Requests for every input, `$fillable` on every model, and never filling `role` or owner ids from the request.
- **Threats it stops:** broken access control (the #1 risk in the OWASP Top 10), for example an organizer editing another organizer's event by changing the id in the URL; and mass assignment, for example a user sending `role=admin` in a profile form.
- **Where:** `AGENTS.md` → Rules → Security.

### Agents can't read secrets
- **What it does:** `.claude/settings.json` denies Claude Code reading `.env` files.
- **Threat it stops:** database passwords or API keys leaking into an AI conversation or a commit.

### CI runs with a read-only token and pinned actions
- **What it does:** the workflow's token can only read the repo, and each third-party action is pinned to an exact commit.
- **Threat it stops:** a compromised or re-tagged action changing what runs in CI (a supply-chain attack).
- **Where:** `.github/workflows/ci.yml`.

## Crucial logic

### Capacity-safe event registration (designed, built in Phase 3c)
- **Problem:** two people click "Register" for the last spot at the same moment. Both requests read "1 spot left" and both succeed, so the event is overbooked. This is called a race condition.
- **Plan:** run registration inside a database transaction and lock the event row with `lockForUpdate()`. The second request waits until the first one finishes, then sees "0 spots left".
- **Where:** `AGENTS.md` → Security, `docs/PLAN.md` → 3c.

## Architecture and decisions

### D-001: Laravel instead of continuing with plain PHP
- **Context:** the old app had hand-written auth, a singleton PDO class and no migrations.
- **Decision:** rebuild on Laravel 13.
- **Alternatives:** keep plain PHP; Symfony.
- **Why:** Laravel gives tested auth, CSRF protection, an ORM with migrations, authorization and queues out of the box, and has the largest PHP ecosystem for a future SaaS.
- **Trade-off:** more to learn up front, and the old code is replaced rather than improved.

### D-002: Inertia + React + TypeScript instead of a separate API and SPA
- **Context:** we wanted React and TypeScript on the frontend.
- **Decision:** the official Laravel React starter kit (Inertia v3, React 19, TypeScript, Tailwind).
- **Alternatives:** Blade + Alpine (less React learning); a separate React app talking to a Laravel JSON API (two apps, token auth, CORS).
- **Why:** one app and one deploy. Laravel keeps routing, sessions and auth, so there's no API auth to secure. React pages get their data as typed props.
- **Trade-off:** no public API yet. If a mobile app is needed later, add one with Sanctum next to Inertia.

### D-003: New sign-ups are attendees, only admins promote
- **Context:** three roles, and anyone can sign up.
- **Decision:** default role `attendee`; only an admin can change roles.
- **Alternatives:** let people pick "organizer" at sign-up.
- **Why:** stops anyone from making themselves an organizer and posting spam events.
- **Trade-off:** organizers need an admin to approve them. A "request organizer access" flow can come later.

### D-004: One role column, not a roles/permissions package
- **Decision:** a `role` column with a PHP enum, plus Laravel Policies.
- **Alternatives:** `spatie/laravel-permission`.
- **Why:** three fixed roles don't need a permissions table. Policies are the Laravel way and easy to test.
- **Trade-off:** per-organization roles for the SaaS will need a pivot table later (planned in `ARCHITECTURE.md`).

### D-005: SQLite in development and tests (superseded by D-008)
- **Why:** nothing to install, and tests run in memory and fast. Eloquent and migrations hide most database differences.
- **Trade-off:** a few MySQL- or Postgres-specific behaviours won't be caught in tests. Can add a MySQL service to CI later.

### D-006: CI before any app code, with a "detect" job
- **Decision:** add CI now. A first job checks for `artisan`; the real jobs are skipped until it exists.
- **Why:** checks are in place from the first Laravel commit, and `main` stays green meanwhile.

### D-007: Two kinds of logs, application logs and an audit log
- **Decision:** file logs (Monolog, daily files, request ids) for debugging, plus an `audit_logs` table for "who did what" written by a small `AuditLogger` class.
- **Alternatives:** file logs only; `spatie/laravel-activitylog`.
- **Why:** file logs are for developers and rotate away. An audit trail of logins, role changes and admin actions needs to be queryable and kept for a year. Writing our own logger is small and teaches how it works.
- **Trade-off:** we maintain it ourselves.

### D-008: PostgreSQL everywhere, self-hosted for development
- **Context:** the owner wants Postgres now, and to run the database server themselves on an Ubuntu laptop to learn server setup.
- **Decision:** PostgreSQL 18 for local dev, tests (`ems_testing` database), CI (a Postgres service container) and production. Replaces D-005.
- **Alternatives:** keep SQLite for dev and tests (simpler, but bugs that only happen on Postgres would slip through); run Postgres in Docker (easy to reset, but hides the server admin the owner wants to learn).
- **Why:** dev, tests and production all behave the same. We can use Postgres features (`jsonb`, `inet`, full-text search). Running the server is a useful skill.
- **Trade-off:** tests need a running Postgres and are a little slower than in-memory SQLite. The laptop has to be on and reachable to code.
- **Security notes:** the app has its own `ems` role (not the superuser), passwords use `scram-sha-256`, and the port is only reachable over Tailscale. See `docs/POSTGRES_SETUP.md`.

## Logging and auditing

Designed in `docs/ARCHITECTURE.md` → "Logging and auditing". Request ids are added in Phase 1, and the audit log in Phase 2.

## Known limits and shortcuts

- The plan targets a portfolio app first. Multi-tenancy, payments and a public API are listed under "Later" in `ARCHITECTURE.md`, and the schema leaves room for them.

## Concepts to learn

- **MVC and Laravel's request lifecycle:** how a request goes through routes, middleware and controllers to a response. [Docs](https://laravel.com/docs/lifecycle)
- **Eloquent and migrations:** the ORM and version-controlled schema changes you can roll back. [Migrations](https://laravel.com/docs/migrations), [Eloquent](https://laravel.com/docs/eloquent)
- **Authorization with Policies:** [Docs](https://laravel.com/docs/authorization)
- **Inertia.js:** server-side routing with React pages. [Docs](https://inertiajs.com)
- **OWASP Top 10:** the most common web app security risks. [Site](https://owasp.org/Top10/)
- **GitHub Actions:** [Docs](https://docs.github.com/actions)
- **PostgreSQL and Laravel:** [Laravel database config](https://laravel.com/docs/database), [PostgreSQL docs](https://www.postgresql.org/docs/18/), [pg_hba.conf](https://www.postgresql.org/docs/18/auth-pg-hba-conf.html)

## How to check it yourself

- Open the **Actions** tab on GitHub: the CI run shows "Detect Laravel app" passing and the other jobs skipped.
- Read `AGENTS.md` and try to explain each Security rule in your own words, including the attack it prevents.
