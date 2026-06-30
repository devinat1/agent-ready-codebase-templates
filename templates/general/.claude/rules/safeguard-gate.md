# Safeguard Gate

Before any non-trivial feature, build, or refactor, invoke the `safeguard`
skill via the Skill tool as your first action. Do not read the skill file
manually when a native Skill tool is available.

Do not write code, scaffold, edit files, or produce implementation plans until
`safeguard` completes with a Build Brief or the user opts out.

Skip `safeguard` when the user says to skip it, already provided a detailed
plan or issue, or is addressing bounded review comments.

Use `clarify` for vague ideas and discovery requests.

For clear bug fixes, diagnose directly unless the fix becomes broad,
architectural, or unclear in scope.
