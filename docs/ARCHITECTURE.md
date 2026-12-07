# Architecture

The target design for the Laravel version of the app. Update this file in the same PR as any change to the schema, roles or folder layout.

## Roles and authorization

`users.role` holds one of the values of the `App\Enums\UserRole` backed enum: `admin`, `organizer`, `attendee` (default).

- `Gate::before` in `AppServiceProvider` returns `true` for admins, so admins pass every policy check.
- Policies decide everything else:

| Policy method | attendee | organizer | admin |
|---|---|---|---|
| `EventPolicy::viewAny` / `view` (published) | yes | yes | yes |
| `EventPolicy::view` (draft) | no | owner only | yes |
| `EventPolicy::create` | no | yes | yes |
| `EventPolicy::update` / `delete` | no | owner only | yes |
| `EventPolicy::viewRegistrations` | no | owner only | yes |
| `EventRegistrationPolicy::create` | yes, if event is published, upcoming, not full, not already registered | same | same |
| `EventRegistrationPolicy::delete` | own only | own only | yes |
| `CategoryPolicy::create` / `update` / `delete` | no | no | yes |
| `UserPolicy::updateRole` | no | no | yes, but not on themselves |

Guests can browse and view published events. Registering needs a verified email (`verified` middleware).

## Database schema

PostgreSQL 18, accessed through Eloquent on the `pgsql` connection. Enum-like columns are `string` columns with PHP enum casts rather than Postgres `ENUM` types, so adding a value doesn't need an `ALTER TYPE` migration.

All tables have `id` (bigint) and `created_at` / `updated_at` unless noted.

### users (from the starter kit, plus `role`)

| Column | Type | Notes |
|---|---|---|
| name | string | |
| email | string, unique | |
| email_verified_at | timestamp, nullable | |
| password | string | hashed by the `hashed` cast |
| role | string | `UserRole` enum, default `attendee`, indexed |
| two-factor columns, remember_token | | from the starter kit |

### categories

| Column | Type | Notes |
|---|---|---|
| name | string, unique | |
| slug | string, unique | generated from name |

### events

| Column | Type | Notes |
|---|---|---|
| organizer_id | foreignId → users | `restrictOnDelete()` so organizers with events can't be hard-deleted |
| category_id | foreignId → categories, nullable | `nullOnDelete()` |
| title | string | |
| slug | string, unique | used in public URLs |
| description | text | plain text or Markdown, never raw HTML |
| venue | string, nullable | null when online |
| is_online | boolean, default false | |
| online_url | string, nullable | only shown to registered attendees |
| starts_at | dateTime | indexed |
| ends_at | dateTime | must be after `starts_at` |
| capacity | unsignedInteger, nullable | null means unlimited |
| status | string | `EventStatus` enum: `draft`, `published`, `cancelled`; default `draft`; indexed |
| published_at | timestamp, nullable | |
| cover_image_path | string, nullable | stored on the `public` disk |
| deleted_at | timestamp, nullable | soft deletes |

Indexes: `(status, starts_at)` for the browse page.

### event_registrations

| Column | Type | Notes |
|---|---|---|
| event_id | foreignId → events | `cascadeOnDelete()` |
| user_id | foreignId → users | `cascadeOnDelete()` |
| status | string | `RegistrationStatus` enum: `confirmed`, `cancelled` |
| cancelled_at | timestamp, nullable | |

Unique index on `(event_id, user_id)`. Re-registering after cancelling flips the existing row back to `confirmed`.

### audit_logs

Append-only record of security-relevant and business-critical actions. No `updated_at`.

| Column | Type | Notes |
|---|---|---|
| user_id | foreignId → users, nullable | who did it; `nullOnDelete()` so the log outlives the user; null for guests and system jobs |
| action | string, indexed | dotted verb, for example `auth.login_failed`, `user.role_changed`, `event.published`, `registration.created` |
| auditable_type / auditable_id | nullableMorphs | the record it was done to |
| properties | jsonb, nullable | extra detail, for example `{"from": "attendee", "to": "organizer"}`. Never passwords or tokens |
| ip_address | ipAddress (Postgres `inet`), nullable | |
| user_agent | string, nullable | truncated to 255 |
| created_at | timestamp, indexed | |

### Relationships

- `User` hasMany `Event` (as `organizedEvents`, foreign key `organizer_id`), hasMany `EventRegistration`, belongsToMany `Event` through `event_registrations` (as `registeredEvents`).
- `Event` belongsTo `User` (as `organizer`), belongsTo `Category`, hasMany `EventRegistration`, belongsToMany `User` (as `attendees`).
- `Category` hasMany `Event`.

### Model scopes

- `Event::published()`: `status = published`.
- `Event::upcoming()`: `starts_at > now()`.
- `Event::ownedBy(User $user)`.
- `Event::search(?string $term)`: case-insensitive `whereLike()` on `title` / `description` (`ILIKE` on Postgres), for now. Later: Postgres full-text search (`whereFullText()` with a GIN index) or Laravel Scout.

## Folder layout (Laravel conventions plus a few additions)

```
app/
  Actions/            single-purpose business logic (RegisterForEvent, CancelRegistration, PublishEvent)
  Enums/              UserRole, EventStatus, RegistrationStatus
  Http/
    Controllers/
      EventController.php                 public browse + show
      EventRegistrationController.php     store / destroy for the logged-in user
      Organizer/EventController.php       organizer CRUD for their own events
      Admin/UserController.php, Admin/EventController.php, Admin/CategoryController.php
    Requests/         StoreEventRequest, UpdateEventRequest, UpdateUserRoleRequest, ...
    Resources/        EventResource, etc., to shape Inertia props
  Models/             User, Event, Category, EventRegistration, AuditLog
  Listeners/          LogAuthenticationEvents (login, failed login, lockout, logout, password reset)
  Support/            AuditLogger (one place that writes audit_logs)
  Http/Middleware/    AssignRequestId
  Policies/           EventPolicy, EventRegistrationPolicy, CategoryPolicy, UserPolicy
database/
  factories/  migrations/  seeders/
resources/js/
  pages/events/       index.tsx, show.tsx
  pages/organizer/events/  index.tsx, create.tsx, edit.tsx, registrations.tsx
  pages/admin/        users/index.tsx, events/index.tsx, categories/index.tsx
  pages/dashboard.tsx         "My registrations" for attendees, summary for organizers/admins
  components/  layouts/  types/
routes/
  web.php             public + attendee routes
  organizer.php       prefix /organizer, middleware auth, verified
  admin.php           prefix /admin, middleware auth, verified, can:admin
tests/
  Feature/  Unit/
```

## Routes (summary)

| Method & URL | Who | Action |
|---|---|---|
| GET `/events` | anyone | browse published upcoming events, search, filter by category, paginated |
| GET `/events/{event:slug}` | anyone (drafts: owner/admin) | event details |
| POST `/events/{event}/registrations` | verified user | register |
| DELETE `/events/{event}/registrations` | verified user | cancel own registration |
| GET `/dashboard` | logged in | role-aware dashboard |
| `/organizer/events` resource | organizer, admin | CRUD own events |
| GET `/organizer/events/{event}/registrations` | owner, admin | attendee list, CSV export later |
| `/admin/users` index + PATCH role | admin | manage users and roles |
| `/admin/events` index, DELETE | admin | moderate any event |
| `/admin/categories` resource | admin | manage categories |
| GET `/admin/audit-logs` | admin | read-only audit log, filter by user, action and date |

## Logging and auditing

The app keeps two kinds of logs. They answer different questions.

### 1. Application logs (files): "what went wrong, and where?"

Laravel's logger (Monolog), configured in `config/logging.php`, for debugging and errors.

- **Channels:** `LOG_CHANNEL=stack` with `LOG_STACK=daily` locally (one file per day in `storage/logs`, 14 days kept). In production log to `stderr` so the host collects them, or keep `daily`.
- **Levels:** `error` for failures that need a fix, `warning` for suspicious but handled things (lockouts, a 403 on an admin route), `info` for key business events, `debug` for development only. Production runs at `LOG_LEVEL=info`.
- **Context on every line:** the `AssignRequestId` middleware puts a `request_id` (and `user_id` when logged in) into Laravel's `Context` facade, so every log line from one request can be found together. The id is also sent back in an `X-Request-Id` header.
- **Never log** passwords, tokens, session ids, full request bodies or personal data beyond the user id.
- **Reading logs locally:** `php artisan pail` (already part of `composer run dev`) tails them live, with filters such as `--filter="auth"` or `--user=1`.
- Unhandled exceptions are reported automatically. Tests use the `null` channel unless a test asserts on logs.

### 2. Audit log (database): "who did what, and when?"

The `audit_logs` table, for security and accountability. Admins can read it at `/admin/audit-logs`.

- Written in one place, `App\Support\AuditLogger::log(string $action, ?Model $subject = null, array $properties = [])`. It fills in the user, IP and user agent from the current request.
- Called from Actions and controllers right after the change succeeds, inside the same DB transaction when there is one, so a rolled-back change leaves no log row.
- `LogAuthenticationEvents` listens to Laravel's `Login`, `Failed`, `Lockout`, `Logout` and `PasswordReset` events. Failed logins record the email that was tried, never the password.
- What gets audited: auth events, role changes, event create / publish / cancel / delete, registration create / cancel, category changes, and any admin action on someone else's data.
- `AuditLog` uses Laravel's `Prunable` trait to delete rows older than 365 days; the scheduler runs `model:prune` daily.
- Rows are never updated or deleted by app code. There are no edit routes.

**Decision:** a small hand-written audit logger instead of a package such as `spatie/laravel-activitylog`. It's about 50 lines, it's easy to learn from, and it only records what we choose. Switching to the package later is a data migration, not a rewrite.

## Security checklist

- Fortify gives hashed passwords, CSRF, rate-limited login, email verification and optional 2FA. Keep them on.
- Rate-limit registration endpoints (`throttle:` middleware).
- Policies on every controller action. Feature tests assert 403 for the wrong role.
- Form Requests on every write. Mass assignment protected with `$fillable`.
- Inertia props trimmed with Resources. `online_url` only sent to registered attendees, the owner and admins.
- Uploaded images validated (`image`, `max:2048`, mime types) and stored with generated names.
- Production: `APP_DEBUG=false`, HTTPS, secure session cookies.
- Security events (failed logins, lockouts, role changes, admin actions) are written to the audit log. Secrets never appear in either log.

## Later, for the SaaS step (not now)

- Multi-tenancy: an `organizations` table, `organization_user` pivot with per-org roles, and `organization_id` on events. Keep `organizer_id` on events so this is an additive migration.
- Paid tickets with Laravel Cashier (Stripe), ticket types, QR check-in.
- Queued email notifications (registration confirmation, reminders, cancellations).
- Public JSON API with Laravel Sanctum, if a mobile app is needed.
- Full-text search with Laravel Scout.
