# TypeScript Agent Guidance

Use this guidance for TypeScript, JavaScript, Next.js, Vite, Bun, npm, pnpm, or
Yarn projects.

## Defaults

- Prefer the package manager implied by the lockfile:
  - `bun.lock` or `bun.lockb`: Bun
  - `pnpm-lock.yaml`: pnpm
  - `yarn.lock`: Yarn
  - `package-lock.json`: npm
- Prefer existing scripts from `package.json`; do not invent new commands unless
  the task requires them.
- Keep generated files and dependency lockfile churn out of the diff unless the
  change requires dependency updates.

## TypeScript

- Use `const` by default.
- Prefer explicit domain names over abbreviations.
- Avoid `any`, non-null assertions, and broad casts.
- Use `import type` for type-only imports.
- Keep nullable and optional states meaningful. Do not use fallback defaults to
  hide unclear data boundaries.

## React and UI

- Follow the existing component and styling system.
- Prefer accessible native controls for interaction.
- Keep data fetching, parsing, and side effects outside presentation components
  when the codebase already has helpers or hooks for that boundary.
- Do not add a new design system or styling library for a local change.

## Verification

Discover scripts in `package.json` and run the narrowest relevant checks, such
as:

```bash
bun test
bunx tsc --noEmit
pnpm test
pnpm typecheck
npm test
npm run typecheck
```

If no script exists, say what could not be verified instead of inventing one.
