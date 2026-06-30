---
name: clarify
description: Use when a user has a vague idea, wants discovery before design or implementation, asks what to build, or needs requirements made concrete.
---

# Clarify

Turn an unclear request into a copy-pasteable prompt for a future coding agent.

## Hard Gate

Do not write code, scaffold projects, produce implementation plans, or edit
project files while this skill is active. The output is a prompt only.

## Workflow

1. Inspect nearby repository context when it can answer obvious questions.
2. Ask one question at a time.
3. Cover purpose, constraints, users, success criteria, non-goals, edge cases,
   and what "done" means.
4. Keep asking until the request is specific enough for another agent to act on
   without the conversation history.
5. End with only a fenced prompt.

## Final Output

The final message should contain a single fenced code block:

```text
Build [what].

Goal:
- [why this matters]

Constraints:
- [constraint]

Done when:
- [success criterion]

Out of scope:
- [non-goal]

Open questions:
- [only if still unresolved]
```
