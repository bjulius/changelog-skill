---
name: Changelog Checker
description: Check the Claude Code CLI changelog for updates since your last check and summarize significant changes
---

# Claude Code Changelog Checker

This skill fetches the official Claude Code CLI changelog, tracks when you last checked it, and provides a summary of new changes.

## When to Use This Skill

Use this skill when:
- You want to know what's new in Claude Code
- You ask "check the changelog" or "what's new in Claude Code"
- You want to catch up on recent Claude Code updates

## Instructions

When this skill is invoked, follow these steps:

### Step 1: Read the Last Check Date

Read the file `.claude/last-check.txt` in the current project directory to get the last check date.

- If the file exists, parse the ISO date (e.g., `2025-01-15`)
- If the file doesn't exist, default to 30 days before today's date

### Step 2: Fetch the Changelog

Use WebFetch to retrieve the changelog from the official GitHub Releases page:
`https://github.com/anthropics/claude-code/releases`

### Step 3: Parse and Filter Releases

From the fetched content:
- Identify all releases with their version numbers and dates
- Filter to only include releases newer than the last check date

### Step 4: Present the Summary

Format the output as follows:

```
## Claude Code Changelog Summary
**Period**: [Last Check Date] → [Today's Date]
**Total Releases**: [Count]

### Releases
- [version] ([date]) - [brief description]
...

### Most Significant Changes

**[version] ([date])**
- [change] - [why it's significant]
...
```

#### Significance Criteria

Include multiple changes per release when warranted. Determine significance based on:
- **Security fixes** - Always include (critical for users to know)
- **Breaking changes** - Always include (may require user action)
- **Major new features** - New capabilities users should know about
- **Workflow improvements** - Changes that affect daily usage
- **Performance improvements** - Noticeable speed or efficiency gains

Skip minor bug fixes and trivial changes unless they fix a common pain point.

### Step 5: Update the Last Check Date

After presenting the summary, update `.claude/last-check.txt` with today's date in ISO format (YYYY-MM-DD).

If the `.claude` directory doesn't exist in the project, create it first.

## Example Output

```
## Claude Code Changelog Summary
**Period**: January 7, 2025 → January 19, 2025
**Total Releases**: 8

### Releases
- v2.1.12 (Jan 17) - Bug fix release
- v2.1.11 (Jan 17) - MCP connection fix
- v2.1.9 (Jan 16) - Multiple features
- v2.1.7 (Jan 14) - Security & features
- v2.1.6 (Jan 13) - Skill discovery & UI
- v2.1.5 (Jan 12) - Temp directory config
- v2.1.4 (Jan 11) - Background tasks control
- v2.1.3 (Jan 9) - Major: Merged commands & skills

### Most Significant Changes

**v2.1.9 (Jan 16)**
- `auto:N` syntax for MCP tool search - Fine-tune auto-enable threshold for MCP tools
- External editor support (Ctrl+G) - Use your preferred editor for complex inputs

**v2.1.7 (Jan 14)**
- Fixed wildcard permission rules security vulnerability - Critical security fix
- MCP tool search auto mode enabled by default - Improves tool discoverability

**v2.1.6 (Jan 13)**
- Automatic skill discovery from nested directories - Skills found automatically in subdirectories
- Context window percentage in status line - Better visibility into token usage

**v2.1.3 (Jan 9)**
- Merged slash commands and skills - Major simplification of the mental model
- Tool hook execution timeout increased to 10 minutes - Better support for long-running hooks

**v2.1.2 (Jan 9)**
- Fixed command injection vulnerability - Critical security fix in bash processing
- OSC 8 hyperlinks for file paths - Clickable file paths in supported terminals
```

## Data Source

The official source for Claude Code releases is:
https://github.com/anthropics/claude-code/releases

This is maintained by Anthropic and contains the authoritative changelog with version tags, dates, and detailed release notes.
