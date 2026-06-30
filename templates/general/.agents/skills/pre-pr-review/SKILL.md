---
name: pre-pr-review
description: Use after implementation and before opening a PR or handing work back as ready.
---

# Pre-PR Review

Run a final repository-specific check before opening a pull request or telling
the user a feature is ready.

## Workflow

1. Inspect the branch diff against the target base.
2. Confirm the diff only changes files relevant to the request.
3. Check for secrets, generated artifacts, debug logs, and unrelated formatting
   churn.
4. Run the smallest meaningful verification commands for the changed areas.
5. Review stack-specific guidance in `docs/agents/languages/` when present.
6. Run or apply the maintainability audit in
   `.agents/skills/thermo-nuclear-code-quality-review/SKILL.md`.

## Output

Report:

- changed areas;
- verification commands and results;
- findings ordered by severity;
- unresolved risks or skipped checks.
