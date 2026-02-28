# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository:** fcardix/buildalpha
**Status:** New / Uninitialized — no source code has been committed yet.

This CLAUDE.md will evolve as the project grows. When code is added, update this file to reflect the actual stack, structure, and conventions in use.

---

## Git Workflow

### Branch Naming

- Feature branches created by Claude must follow the pattern: `claude/<description>-<session-id>`
- Human feature branches: `feature/<description>` or `<username>/<description>`
- Fixes: `fix/<description>`
- Never push directly to `main` or `master` without explicit permission.

### Commit Messages

Write clear, imperative-style commit messages:

```
Add user authentication module
Fix off-by-one error in pagination logic
Update CLAUDE.md with project conventions
```

- First line: 50 characters or fewer, imperative mood
- Leave a blank line before any extended description
- Reference issue numbers where applicable: `Closes #42`

### Push Protocol

Always push with tracking:

```bash
git push -u origin <branch-name>
```

If a push fails due to network error, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

---

## Development Workflow

### Before Making Changes

1. Read and understand existing code before modifying it.
2. Check for related tests and understand what they cover.
3. Identify all files that will be affected.

### Making Changes

- Prefer editing existing files over creating new ones.
- Keep changes minimal and focused — only do what was asked.
- Do not add unrequested features, refactoring, docstrings, or comments.
- Do not introduce backwards-compatibility shims for code that is simply being changed.

### After Making Changes

1. Verify the change is correct and complete.
2. Run any available tests or linters.
3. Commit with a descriptive message.
4. Push to the designated branch.

---

## Code Conventions

> **Note:** This section should be updated with language/framework-specific conventions once the project stack is established.

### General

- Avoid over-engineering. Write the minimum code needed to solve the problem.
- Do not add error handling for scenarios that cannot occur.
- Trust framework and internal code guarantees; only validate at system boundaries (user input, external APIs).
- Three similar lines of code are better than a premature abstraction.

### Security

- Never commit secrets, credentials, or API keys.
- Validate and sanitize all external input.
- Avoid known vulnerability patterns: SQL injection, XSS, command injection, path traversal.
- Use environment variables for sensitive configuration; reference `.env.example` if one exists.

---

## Project Structure

> **Note:** This section is a placeholder. Update it once source code exists.

```
buildalpha/
├── CLAUDE.md          # This file
└── (source code TBD)
```

---

## Testing

> **Note:** Update this section once a testing framework is chosen.

- Run all tests before committing.
- Do not mark a task complete if tests are failing.
- Write tests for new functionality when a testing framework is in place.

---

## Environment Setup

> **Note:** Update this section once dependencies and tooling are established.

Document here:
- Required runtime versions (Node, Python, Go, etc.)
- How to install dependencies
- How to set up environment variables
- How to run the project locally

---

## AI Assistant Guidelines

### Scope

- Only make changes that are directly requested or clearly necessary.
- Ask before performing risky or irreversible actions (force push, file deletion, dropping data).
- When uncertain about intent, ask rather than assume.

### Risky Actions Requiring Confirmation

The following require explicit user approval before proceeding:

- Deleting files or branches
- Force-pushing (`--force`)
- Hard-resetting (`git reset --hard`)
- Modifying CI/CD pipelines
- Pushing to shared/protected branches
- Any action that affects systems outside the local repository

### Research Before Acting

- Read files before editing them.
- Understand the existing pattern before introducing a new one.
- Search the codebase for related code before writing something new.

---

*Last updated: 2026-02-28 — Initial creation for empty repository.*
