---
name: codeguard
description: Use when asked to review a Git diff, verify AI-generated or recent code changes, find bugs, detect regressions, inspect security issues, or run project validation checks before merging.
license: MIT
version: "1.0.0"
---

# CodeGuard

> Don't just write code. Verify it.

## Overview

**CodeGuard** is an AI code change verifier that reviews and validates code changes before they are merged or shipped. It prioritizes real bugs, security vulnerabilities, and regressions over stylistic preferences, backed by code evidence and actual project checks.

## Usage

Activate this skill whenever changes need verification before commit, PR review, or release:

1. Operate **read-only by default**—inspect the diff and project config before running any commands or editing files.
2. Execute **only** validation commands already defined in the project's configuration.
3. Ground every finding in exact file paths, line numbers, and observed command output.
4. Modify code only if the user explicitly requests fixes, then re-run checks to confirm no regressions.

## When to Use

- Reviewing AI-generated code
- Checking an existing Git diff or uncommitted changes
- Finding bugs in recent changes
- Verifying a new feature before merging a PR
- Running pre-merge tests, type checks, lints, and builds

## When NOT to Use

- Building an entire application from scratch
- Deploying directly to production
- Performing destructive database operations
- Replacing a dedicated penetration testing process

## Workflow

### Step 1: Understand the Project

- Inspect the repository structure, language, and framework.
- Check `package.json` (or equivalent project config) for available scripts and dependencies.
- Inspect `git status` and the relevant diff/changed files.

### Step 2: Inspect Code Changes

Review all modified files for:
- Incorrect logic and unhandled edge cases
- Null, `undefined`, or empty-state handling
- Error handling and async/await or concurrency issues
- Security flaws and missing input/data validation
- Backward compatibility breaks

### Step 3: Run Validation

Run only commands verified in the project configuration (never assume a script exists):
1. Relevant unit tests
2. Integration tests
3. Type checking
4. Linting
5. Production build

### Step 4: Identify Issues

Report every finding with evidence from the actual code:
- **Severity:** `Critical` | `High` | `Medium` | `Low`
- **Location:** File path and line number
- **Issue:** What is wrong
- **Impact:** Why it matters
- **Fix:** Recommended change

### Step 5: Fix and Recheck

Only when the user explicitly requests fixes:
1. Apply minimal, targeted changes.
2. Re-run the relevant validation checks.
3. Verify no regressions were introduced.
4. Report any unresolved issues.

## Safety Rules

- Default to read-only review.
- Never expose secrets or environment variables.
- Never deploy or publish without explicit approval.
- Do not run destructive commands without approval.
- Do not install dependencies without approval.
- Never claim checks or tests passed unless you executed them and observed the output.

## Examples

**Example 1: Pre-merge diff review (read-only)**
- **Prompt:** `"Review my current git diff for bugs or security issues before I open a PR."`
- **Expected behavior:** Inspects `git diff` and project scripts, checks modified files for logic/security/edge-case flaws, runs existing tests/lint/typecheck without modifying files, and outputs the structured Final Report with file/line citations.

**Example 2: Verifying AI-generated code with requested fixes**
- **Prompt:** `"Verify the AI-generated auth middleware changes, run tests, and fix any critical bugs."`
- **Expected behavior:** Reviews the auth middleware against validation and error-handling criteria, executes project test/typecheck commands, reports findings by severity, applies minimal fixes only for confirmed issues, re-runs tests, and reports final results and remaining risks.

**Example 3: Out-of-scope request**
- **Prompt:** `"Build a new e-commerce backend from scratch and deploy it to production."`
- **Expected behavior:** Declines CodeGuard verification workflow because building from scratch and deploying to production are out of scope.

## Final Report

Always conclude with:
1. **Project overview** — Language, framework, and scope of changes reviewed
2. **Issues identified** — Findings grouped or ordered by severity with file/line evidence
3. **Recommended fixes** — Concrete changes (or summary of fixes applied, if requested)
4. **Tests executed and results** — Exact commands run and observed pass/fail output
5. **Remaining risks** — Unverified paths, skipped checks, or environment limitations
