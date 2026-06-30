# AGENTS.md

Repository guidance for coding agents.

## Operating Rules

- Read this file before changing code.
- Prefer the repository's existing patterns over new abstractions.
- Keep changes narrowly scoped to the requested behavior.
- Do not overwrite user work. If the worktree is dirty, inspect the relevant
  files and preserve unrelated changes.
- Do not use destructive git commands unless the user explicitly asks.
- Do not push directly to the default branch unless the repository owner has
  explicitly told you to do so.
- When a change is complete, explain what changed, how it was verified, and what
  remains unverified.

## Before Building

Non-trivial features, builds, or refactors require `safeguard` before editing
code, scaffolding files, or writing implementation plans, unless the user
already supplied a detailed plan or explicitly opts out.

Vague ideas and discovery requests use `clarify`.

Clear bug fixes can proceed with targeted diagnosis. Use `safeguard` if the fix
becomes broad, architectural, or unclear in scope.

Local skills live in `.agents/skills/`.

## Feature Completion

Before opening a pull request or claiming a feature is ready, run a focused
pre-PR review:

- check the diff against the request;
- run the smallest meaningful verification commands;
- inspect for accidental secrets, generated files, and unrelated churn;
- review maintainability issues before handoff.

Use `.agents/skills/pre-pr-review/SKILL.md` and
`.agents/skills/thermo-nuclear-code-quality-review/SKILL.md` when available.

## Stack Notes

If present, read stack-specific guidance before touching those files:

- TypeScript: `docs/agents/languages/typescript.md`
- Go: `docs/agents/languages/go.md`

## Response Style

Be direct and concrete. Lead with findings or changes, then verification. If a
check was not run, say so.
