# Git Rules

Keep commits small.

One logical change per commit.

---

# Commit Messages

Use Conventional Commits.

Examples:

feat(api): add prediction endpoint

fix(database): correct foreign key

refactor(service): simplify probability engine

test(prediction): add edge case coverage

docs(readme): update installation guide

---

# Branch Strategy

main

↓

develop

↓

feature/*

↓

bugfix/*

↓

hotfix/*

---

# Before Committing

Verify:

- Project builds
- Tests pass
- No debug code
- No commented code
- No unused imports

---

# Pull Requests

Describe:

- Objective
- Scope
- Risks
- Tests executed

---

# Never

Never mix:

- Refactoring
- Bug fixes
- New features

inside the same commit.