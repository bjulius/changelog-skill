---
name: changelog-skill
description: Use when the user asks "what's new in Claude Code", "check the changelog", or wants to catch up on recent Claude Code CLI updates. Fetches official releases and summarizes significant changes.
---

# Claude Code Changelog Checker

Check the official Claude Code CLI changelog for updates since your last check.

## Quick Start

1. Read last check date from `.claude/last-check.txt` (default: 30 days ago)
2. Fetch releases from `https://github.com/anthropics/claude-code/releases`
3. Filter releases newer than last check date
4. Present summary with significant changes
5. Update `.claude/last-check.txt` with today's date

## Workflow

**Read state** → Check `.claude/last-check.txt` for ISO date (YYYY-MM-DD)

**Fetch** → Use WebFetch on `https://github.com/anthropics/claude-code/releases`

**Filter** → Only include releases newer than last check date

**Summarize** → See [detailed-workflow.md](references/detailed-workflow.md) for output format and significance criteria

**Update** → Write today's date to `.claude/last-check.txt` (create `.claude/` if needed)

## Significance Criteria

Always include: **Security fixes**, **Breaking changes**, **Major features**
Consider: Workflow improvements, performance gains
Skip: Minor bug fixes, trivial changes

See [example-output.md](references/example-output.md) for a complete example.
