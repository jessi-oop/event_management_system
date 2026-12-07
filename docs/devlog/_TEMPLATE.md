# Phase N: <name>

**Dates:** YYYY-MM-DD to YYYY-MM-DD · **PRs:** #… · **Branch:** `…`

## Summary

Two or three sentences: what the app can do now that it couldn't before.

## What was added

| Area | Files | What it does |
|---|---|---|
| | | |

## Security

For each protection:

### <Name of the protection>
- **What it does:**
- **Threat it stops:** (for example: an organizer editing someone else's event by changing the ID in the URL)
- **Where:** `path/to/File.php:line`
- **How it's tested:** `tests/Feature/...`

## Crucial logic

For each piece of logic that would break the app if it were wrong:

### <Name>
- **What it does:**
- **How it works, step by step:**
  1.
- **Edge cases handled:**
- **Where:** `path:line`

## Architecture and decisions

### D-0XX: <Decision title>
- **Context:** what problem needed a decision
- **Decision:** what we chose
- **Alternatives:** what else was considered
- **Why:** the reasons
- **Trade-off:** what we gave up

## Logging and auditing

What this phase writes to the application log and the audit log, and why.

## Known limits and shortcuts

What's deliberately left simple, and what would need to change for production or the SaaS version.

## Concepts to learn

Laravel or general concepts this phase relies on, with one link each to the official docs.

- **<Concept>:** one-line explanation. [Docs](https://laravel.com/docs/…)

## How to check it yourself

Commands or clicks that show the work, for example `php artisan test --filter=EventPolicy` or "log in as organizer@example.com and try to edit another organizer's event".
