# my-skills

Personal Claude Code skill library — PR content management and code review.

---

## PR Management Skills

### `/pr-manage` — PR Content Manager

Create, update, draft, and review pull request content.

```
/pr-manage                    # Smart mode — detects context
/pr-manage create             # Generate title + body and create the PR
/pr-manage draft              # Preview PR description without creating
/pr-manage update 123         # Update PR #123 (title, body, labels, reviewers)
/pr-manage review 123         # Content quality + merge readiness report
```

### `pr-auto-draft` — Model-Invoked Auto-Draft

Activates automatically when you mention pushing or creating a PR. Proactively suggests a title and summary from your commits — no slash command needed.

**Triggers**: "I'm ready to push", "should I open a PR?", "create a pull request", "is this ready for review?"

---

## PR Review Skills

### `/pr-extract` — PR Data Extractor

Extracts all PR data in a structured format: commits, changed files, full diff, inline review comments, discussion threads, CI checks, merge/conflict status, and review decisions.

```
/pr-extract                   # Extract data for the current branch's PR
/pr-extract 123               # Extract data for PR #123
```

### `/pr-review-full` — Full PR Review

Comprehensive multi-dimension review. Spawns parallel specialized agents, scores findings by confidence, and outputs a prioritized report.

```
/pr-review-full               # Review the PR for the current branch
/pr-review-full 123           # Review PR #123
/pr-review-full 123 --post-comment   # Review and post results as a PR comment
```

**Review dimensions:**

| Dimension | Agent | Trigger |
|---|---|---|
| Code logic & correctness | `pr-logic-reviewer` | Always |
| Security vulnerabilities | `pr-security-scanner` | Always |
| Test coverage gaps | inline | Source files changed |
| Merge conflict analysis | `pr-conflict-analyzer` | Conflicts detected |
| PR description quality | inline | Always |
| Silent failure / error handling | inline | Error patterns in diff |

**Confidence scoring**: only findings ≥ 75/100 are reported. Critical (90–100), Important (75–89), Suggestions (50–74).

---

## Review Agents

These are specialized subagents spawned by `/pr-review-full`. They can also be invoked individually via the Agent tool.

### `pr-logic-reviewer`
Reviews code for logic errors, incorrect algorithms, missing edge cases, null/undefined issues, and behavioral correctness. Does not cover security or style.

### `pr-security-scanner`
Scans for security vulnerabilities: injection (SQL, XSS, command), exposed secrets, auth/authorization flaws, insecure crypto, OWASP Top 10. Only reports confirmed/likely vulnerabilities with evidence.

### `pr-conflict-analyzer`
Analyzes merge conflicts. Classifies each conflict (trivial, additive, divergent, structural, deleted), assesses semantic impact, and provides concrete resolution strategies. Only runs when the PR has conflicts.

---

## File Structure

```
my_skills/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── pr-manage/SKILL.md         # /pr-manage slash command
│   ├── pr-auto-draft/SKILL.md     # model-invoked auto-draft
│   ├── pr-extract/SKILL.md        # /pr-extract slash command
│   └── pr-review-full/SKILL.md    # /pr-review-full slash command
├── agents/
│   ├── pr-logic-reviewer.md       # logic & correctness subagent
│   ├── pr-security-scanner.md     # security vulnerabilities subagent
│   └── pr-conflict-analyzer.md    # merge conflict analysis subagent
└── README.md
```

**Globally deployed** (available in all projects):
```
~/.claude/commands/
├── pr-manage.md
├── pr-extract.md
└── pr-review-full.md

~/.claude/agents/
├── pr-logic-reviewer.md
├── pr-security-scanner.md
└── pr-conflict-analyzer.md
```

---

## Requirements

- `gh` CLI installed and authenticated: `gh auth login`
- Git repository with a GitHub remote
- GitHub repository with PRs

---

## Deploying Updates

When you update a skill or agent in `my_skills`, redeploy to make it globally available:

```powershell
# Redeploy a command
Copy-Item "skills\pr-extract\SKILL.md" "$env:USERPROFILE\.claude\commands\pr-extract.md"

# Redeploy an agent
Copy-Item "agents\pr-logic-reviewer.md" "$env:USERPROFILE\.claude\agents\pr-logic-reviewer.md"
```

---

## Skill Types Reference

| Type | Location | Invocation |
|---|---|---|
| User-invoked (slash command) | `skills/<name>/SKILL.md` | `/name [args]` |
| Model-invoked (auto-activates) | `skills/<name>/SKILL.md` | Triggered by context |
| Subagent | `agents/<name>.md` | Spawned via Task tool |
| Global command | `~/.claude/commands/<name>.md` | `/name [args]` from any project |
| Global agent | `~/.claude/agents/<name>.md` | Spawned from any project |
