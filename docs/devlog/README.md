# Dev log

One file per phase from `docs/PLAN.md`, written when the phase is finished. Each entry explains, in plain language, what was built and why, with a focus on:

- **Security:** what each protection does, what attack it stops, and where it lives in the code.
- **Crucial logic:** the parts that would break the app if they were wrong, and how they work step by step.
- **Architecture and decisions:** the choices made, the alternatives, and why one won.

It's a learning record as much as documentation. Read the entries in order to see how the app grew.

## How to write an entry

1. Copy `_TEMPLATE.md` to `phase-NN-<name>.md`.
2. In Claude Code, run `/devlog` to draft it from the branch's changes. Then read it and fix anything that isn't clear to you. If you can't explain a section in your own words, that's the part to dig into.
3. Add a row to the index below and link the entry from the PR description.

Decisions get a number (D-001, D-002, …) that keeps counting across phases, so they can be referenced from code comments and PRs.

## Index

| Phase | Entry | Key decisions |
|---|---|---|
| 0 | [Foundations](phase-00-foundations.md) | D-001 to D-008 |
