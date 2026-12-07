# CLAUDE.md

@AGENTS.md

## Claude Code specifics

- Before starting work, read `docs/PLAN.md` and find the first unchecked task in the current phase. `/next-task` does this for you.
- Use plan mode for anything touching more than three files or the schema. Show the plan before editing.
- After editing PHP, run `vendor/bin/pint` on the changed files. After editing TS/TSX, run `npm run types:check`.
- Run only the tests related to your change while iterating (`php artisan test --filter=...`), then the full suite once before committing.
- When a task is finished, tick it in `docs/PLAN.md` in the same commit.
- When a phase is finished, run `/devlog` to draft its dev log entry before opening the PR. While coding, note decisions you make that aren't in the plan, so the dev log can explain them.
- If Laravel Boost is installed, use its MCP tools (`search-docs`, `database-schema`, `tinker`, `list-routes`) instead of guessing about Laravel APIs or the current schema.
