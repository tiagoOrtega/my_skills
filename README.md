# my-skills

Personal Claude Code plugin marketplace — PR management and code review tools.

## Plugins

### `pr-toolkit`

A complete set of skills and agents for managing and reviewing GitHub pull requests.

**Skills (slash commands):**
- `/pr-manage` — create, update, draft, and review PR content
- `/pr-extract` — extract all PR data (commits, diff, comments, CI, conflicts)
- `/pr-review-full` — full multi-dimension review with parallel agents
- `/pr-auto-draft` — quick PR title and description draft from commits

**Agents (spawned by `/pr-review-full`):**
- `pr-logic-reviewer` — code logic and correctness
- `pr-security-scanner` — OWASP Top 10 and security vulnerabilities
- `pr-conflict-analyzer` — merge conflict classification and resolution

See [`plugins/pr-toolkit/README.md`](plugins/pr-toolkit/README.md) for full documentation.

## Installation

1. Add this repo as a marketplace source in `~/.claude/settings.json`
2. Run `/plugins` in Claude Code
3. Install `pr-toolkit` from the `my-skills` marketplace
