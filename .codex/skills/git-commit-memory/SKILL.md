---
name: git-commit-memory
description: Enforce a standardized Git commit workflow with Conventional Commit messages and a required commit memory summary for every commit. Use when the user asks to commit, recommit, amend a commit, push changes, publish to a remote repository, or define commit standards; do not create separate memory files unless the user explicitly asks.
---

# Git Commit Memory

Use this skill before creating or amending any Git commit. The goal is to make every commit easy to review later: a valid Conventional Commit message plus a short commit memory summary captured in the agent's commit preparation and final response.

## Workflow

1. Inspect repository state:
   - Run `git status --short`.
   - Review staged and unstaged changes with `git diff` and `git diff --cached`.
   - Check recent history with `git log --oneline -5` when choosing the commit style.
   - Do not stage unrelated user changes.

2. Choose a Conventional Commit message:
   - Format: `<type>(<scope>): <summary>`.
   - Omit `(<scope>)` only when no concise scope fits.
   - Keep the summary imperative, present tense, lowercase after the type, and under 72 characters when practical.
   - Use common types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `build`, `ci`, `chore`, `perf`, `revert`.
   - Use `!` after type or scope for breaking changes, and explain the break in the body.

3. Fill commit memory before committing:
   - Do not create a standalone memory file by default.
   - Capture commit memory in the working notes and final response.
   - Include the exact commit message, branch, intent, changed files, validation performed, and follow-ups.
   - If the user or project explicitly provides a memory system, write the same fields there.

4. Stage only intended files:
   - Prefer explicit `git add <path>` commands.
   - Re-check `git status --short` before committing.

5. Commit and optionally push:
   - Run `git commit -m "<message>"`.
   - If the user asked to upload or push, run `git push` after the commit succeeds.
   - If push fails due to authentication, network, or non-fast-forward errors, report the exact blocker and do not rewrite history unless the user asks.

## Commit Memory Template

Before each commit, fill this template in commit preparation notes:

```text
Commit message: <type>(<scope>): <summary>
Branch: <branch>
Intent: <why this commit exists>
Changed files: <important paths only>
Validation: <commands/checks run, or why skipped>
Follow-up: <known next step, or none>
```

## Commit Memory Quality

Write memory for a future maintainer, not a release note audience. Prefer concrete details:

- Good intent: `Add a reusable commit workflow so future agents standardize message format and record commit context.`
- Good validation: `Ran quick_validate.py for the skill; inspected git status to stage only new skill files.`
- Weak validation: `Checked things.`

If validation was not run, say so and explain why.
