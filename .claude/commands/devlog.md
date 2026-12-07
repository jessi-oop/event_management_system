---
description: Draft this phase's dev log entry from the branch's changes
---

Draft the dev log entry for the current phase. Phase or notes from me, if any: $ARGUMENTS

1. Read `docs/devlog/README.md`, `docs/devlog/_TEMPLATE.md` and the latest existing entry, to continue the decision numbering (D-0XX).
2. Read `docs/PLAN.md` to find the phase, and run `git log main..HEAD --oneline` and `git diff main...HEAD --stat`, then read the changed files that matter.
3. Write `docs/devlog/phase-NN-<name>.md` following the template. Write for someone learning Laravel: plain language, short sentences, explain the "why".
   - Security: every protection added, the attack it stops, `path:line`, and the test that covers it.
   - Crucial logic: step-by-step explanation of the logic that would break the app if wrong.
   - Decisions: context, decision, alternatives, why, trade-off. Include decisions you made while coding that weren't in the plan.
   - Logging and auditing: what's logged and audited, and why.
   - Known limits: be honest about shortcuts.
   - Concepts to learn: one link each to the official docs.
4. Add a row to the index in `docs/devlog/README.md`.
5. Show me the entry and ask what's unclear before committing it.
