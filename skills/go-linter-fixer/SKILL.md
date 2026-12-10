---
name: go-linter-fixer
description: Run golangci-lint on Go code and fix any issues found. Use when the user explicitly requests linting, or after changing Go code in a repository whose CI runs no Go lint.
---

Run `golangci-lint run <target> > .tmp/golangci-lint.txt 2>&1` (default target `./...`), then Read/Grep the output file. Respect existing `.golangci.yml`.

## Fix order (safest first)

1. Formatting/style — unused imports/variables, comments, gofmt
2. Error handling — unchecked errors, wrapping with `%w`
3. Code quality — unnecessary conversions, dead code

Rules:
- Minimal, targeted changes. Preserve original logic.
- Never commit or run git commands.
- Do not auto-fix if it might change behavior or involves security/architecture. Report those and ask user.

## Verify

Re-run `golangci-lint run` after fixes. If new issues appear from your changes, fix them.

## Report

```
Linting: X found, Y fixed, Z need manual review
Files modified: [list]
Remaining: [unfixed issues with recommendations]
```
