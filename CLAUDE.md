# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

---

## Repository Status

This is a **newly initialized repository**. No source code, build system, or configuration has been committed yet. This document will be updated as the project evolves.

---

## Git Workflow

### Branches
- **`main`** — stable, production-ready code
- **`claude/<description>-<id>`** — AI-driven feature/task branches; always branch from `main`

### Commit Practices
- Write clear, imperative commit messages: `Add user auth endpoint`, not `added stuff`
- Commits are GPG-signed via SSH (`commit.gpgsign = true`)
- Never force-push to `main`
- Never use `--no-verify` to bypass hooks

### Pushing Changes
```bash
git push -u origin <branch-name>
```
Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) on network failures.

---

## Development Conventions (to be updated as the project grows)

### Code Style
- Conventions will be documented here once a language/framework is chosen.
- Linting and formatting configs should be committed alongside any toolchain setup.

### Testing
- All new features should include tests.
- Instructions for running the test suite will be added here once a test framework is configured.

### Environment
- Copy `.env.example` to `.env` for local development (once created).
- Never commit `.env` or secrets.

---

## For AI Assistants

### Key Rules
1. **Read before editing.** Always read a file before modifying it.
2. **Minimal changes.** Only change what the task requires — no unsolicited refactors, comments, or docstrings.
3. **No speculative abstractions.** Don't build helpers or utilities for hypothetical future use.
4. **No security vulnerabilities.** Avoid command injection, XSS, SQL injection, and OWASP Top 10 issues.
5. **Confirm before destructive actions.** Force pushes, branch deletions, and data-loss operations require explicit user approval.
6. **Never commit secrets.** Refuse to commit `.env` files, credentials, or API keys.

### Searching the Codebase
- Use `Glob` for file pattern searches.
- Use `Grep` for content searches.
- Use the `Explore` agent for broader, multi-step codebase exploration.

### Branch Targeting
All AI-driven development happens on the branch specified at session start (e.g., `claude/add-claude-documentation-vT9L2`). Never push to `main` without explicit instruction.

---

## Repository Metadata

- **Remote:** `hyadinx/hyadinx`
- **Platform:** Linux (x86_64)
- **Signing:** SSH commit signing enabled
- **Last updated:** 2026-03-28
