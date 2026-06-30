# Apply Agent Ready Codebase Templates

Use this prompt inside the repository you want to update.

```text
You are helping apply the open-source Agent Ready Codebase Templates overlay to this repository.

Template source:
https://github.com/devinat1/agent-ready-codebase-templates

Goal:
Make this existing repository more ready for AI coding agents by copying config-only overlays from the template repo. Do not add runnable app code. Do not rewrite the project architecture. Do not run lint, tests, builds, formatters, or package installs unless I explicitly ask afterward.

Rules:
- Leave branch management to me. Do not create, rename, switch, or delete branches.
- Never overwrite, delete, or modify an existing file without asking me first.
- If a destination file already exists, stop for that file and ask me whether to replace it, modify it, skip it, or manually merge it.
- Do not create a report file. Summarize results in chat only.
- Verify only that intended files were copied or skipped because of conflicts.
- Treat the template repo as already populated and authoritative.

Steps:
1. Fetch or clone `https://github.com/devinat1/agent-ready-codebase-templates` into a temporary location outside this repo.
2. Inspect this target repo to auto-detect its stack:
   - TypeScript if files like `package.json`, `tsconfig.json`, `bun.lock`, `pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`, `next.config.*`, `vite.config.*`, or TypeScript source files exist.
   - Go if files like `go.mod`, `go.sum`, `cmd/`, `internal/`, or `.go` source files exist.
3. Always select `templates/general`.
4. Also select every matching language overlay:
   - Select `templates/typescript` when TypeScript is detected.
   - Select `templates/go` when Go is detected.
   - If both TypeScript and Go are detected, apply both overlays.
5. For each selected overlay, copy its files into the same relative paths in this repo.
6. Before copying each file, check whether the destination path already exists:
   - If it does not exist, copy it.
   - If it exists, do not overwrite it. Ask me what I want to replace or modify before taking action on that file.
7. After copying, verify copied files exist at their intended paths.
8. Summarize in chat:
   - Which overlays were selected and why.
   - Which files were copied.
   - Which files were skipped because they already existed.
   - Any decisions you need from me for conflicts.
```
