# CodeGuard

[![Listed on mdskills](https://img.shields.io/badge/Listed%20on-mdskills-0ea5e9)](https://www.mdskills.ai/skills/codegurd)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

> Don't just write code. Verify it.

**CodeGuard** is an AI agent skill (`SKILL.md`) for reviewing and validating code changes before they are merged or shipped. It focuses on catching real bugs, security vulnerabilities, and regressions—backed by exact file/line evidence and actual project checks rather than stylistic nitpicks.

## Installation

### Using mdSkills CLI

```bash
npx mdskills install /codegurd
```

### Manual Installation

Clone the repository or copy `SKILL.md` into your agent's skills directory (for example `.agents/skills/codeguard/` for a project or `~/.agents/skills/codeguard/` globally):

```bash
git clone https://github.com/raunak-chaurasiya/CodeGuard.git
```

## When to Use

- Reviewing AI-generated code
- Checking an existing Git diff or uncommitted changes
- Finding bugs in recent changes
- Verifying a new feature before merging a PR
- Running project-defined tests, type checks, lints, and builds before merge

### When NOT to Use

- Building an entire application from scratch
- Deploying directly to production
- Performing destructive database operations
- Replacing a dedicated penetration testing process

## How It Works

CodeGuard guides the agent through a 5-step verification workflow:

1. **Understand the Project** — Inspects repo structure, language/framework, project config (`package.json` or equivalent), `git status`, and changed files.
2. **Inspect Code Changes** — Checks modified files for logic bugs, edge cases, null/`undefined`/empty handling, async/error handling, security flaws, input validation, and backward compatibility.
3. **Run Validation** — Runs only commands verified in the project configuration (unit tests, integration tests, type checking, linting, production build).
4. **Identify Issues** — Reports each finding with severity (`Critical`, `High`, `Medium`, `Low`), file path and line number, impact, and recommended fix.
5. **Fix and Recheck** *(only when requested)* — Applies minimal targeted fixes, re-runs validation checks, and verifies no regressions.

## Example Prompts

- *"Review my current git diff for bugs or security issues before I open a PR."*
- *"Verify the AI-generated auth middleware changes, run tests, and fix any critical bugs."*
- *"Check these recent commits for regressions and run the project's typecheck and test suite."*

## Safety Rules

- **Read-only by default** — Only modifies files when explicitly asked to apply fixes.
- **No fabricated results** — Never claims tests or checks passed unless actually executed.
- **No unapproved side effects** — Never exposes secrets, installs dependencies, runs destructive commands, or deploys without explicit approval.

## Repository Structure

```text
CodeGuard/
├── SKILL.md                      # Main agent skill definition
├── README.md                     # Documentation and installation guide
├── references/
│   └── review-checklist.md       # Reference checklist placeholder
└── scripts/
    └── run-checks.sh             # Helper validation script placeholder
```

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).
