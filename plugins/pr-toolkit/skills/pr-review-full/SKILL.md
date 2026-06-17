---
name: pr-review-full
description: Run a comprehensive multi-dimension PR review — code logic, security, test coverage, merge conflicts, and PR description quality. Spawns specialized review agents in parallel and produces a prioritized findings report. Use when the user wants to review a PR thoroughly before merging or when asked for a full PR review.
argument-hint: [pr-number] [--post-comment]
allowed-tools: Bash(gh pr view:*), Bash(gh pr diff:*), Bash(gh pr checks:*), Bash(gh pr comment:*), Bash(gh pr list:*), Bash(gh api:*), Bash(gh repo view:*), Bash(git log:*), Bash(git diff:*), Bash(git branch:*), Read, Glob, Task
---

# Full PR Review

Comprehensive pull request review using parallel specialized agents, producing a prioritized, actionable report.

**Arguments:** $ARGUMENTS

Parse `$ARGUMENTS`:
- First token matching a number → PR number
- `--post-comment` flag → post the final report as a PR comment via `gh pr comment`

---

## Phase 1 — Extract PR Data

Before spawning agents, collect all raw PR data in a single pass so agents don't duplicate API calls.

### 1a. Core metadata

```bash
gh pr view [NUMBER] --json \
  number,title,body,author,baseRefName,headRefName,headRefOid,\
  state,isDraft,mergeable,mergeStateStatus,\
  labels,assignees,reviewRequests,reviewDecision,\
  commits,files,comments,reviews,latestReviews,\
  statusCheckRollup,url,createdAt,updatedAt
```

### 1b. Full diff

```bash
gh pr diff [NUMBER]
```

### 1c. Inline review comments

```bash
gh api repos/$(gh repo view --json nameWithOwner --jq .nameWithOwner)/pulls/[NUMBER]/comments \
  --jq '[.[] | {path, line, body, user: .user.login, diff_hunk}]'
```

### 1d. CI checks

```bash
gh pr checks [NUMBER]
```

---

## Phase 2 — Determine Review Scope

Based on the extracted data, determine which review dimensions apply:

| Dimension | Condition |
|---|---|
| **Code Logic** | Always — any changed source files |
| **Security** | Always — any changed source files |
| **Test Coverage** | Changed files include both source + test files, OR source files with no test counterpart |
| **Merge Conflicts** | `mergeable` == `CONFLICTING` |
| **PR Description** | Always — check title + body quality |
| **Error Handling** | Diff contains try/catch, .catch(), except, error, fallback patterns |

Note which dimensions will run.

---

## Phase 3 — Spawn Parallel Review Agents

Launch all applicable review agents **simultaneously** using the Task tool. Pass the full diff and PR metadata as input context to each agent.

### Agent: `pr-logic-reviewer`
**Focus**: Code correctness — logic errors, edge cases, null handling, algorithm mistakes.
**Input**: Full diff + commit messages + changed file list.

### Agent: `pr-security-scanner`
**Focus**: Security vulnerabilities — injection, exposed secrets, auth issues, validation gaps.
**Input**: Full diff + changed file list.

### Agent: `pr-conflict-analyzer`
**Focus**: Merge conflict analysis — identifies what the conflicts mean and how to resolve them.
**Input**: Diff sections showing conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
**Only run if**: `mergeable == CONFLICTING`

### Agent: `pr-test-coverage-reviewer` (inline agent — no separate file)
**Focus**: Test coverage gaps in the PR.
**Instructions**:
- Review the diff for new functions, branches, and logic paths
- Check if test files were added/modified alongside source changes
- Identify critical behaviors that are not covered by tests
- Rate each gap 1-10 (10 = critical, will cause production regression)
- Only report gaps rated ≥ 7
**Only run if**: diff contains source code changes

### Agent: `pr-description-reviewer` (inline agent — no separate file)
**Focus**: PR description completeness and quality.
**Instructions**:
- Does the title clearly describe the change? (imperative verb, ≤72 chars, specific)
- Does the body have a Summary explaining *why*, not just *what*?
- Is there a Test Plan with concrete verification steps?
- Are any breaking changes called out?
- Are related issues linked?
- Rate overall description quality: COMPLETE / NEEDS_IMPROVEMENT / INCOMPLETE
- List specific missing or weak sections

---

## Phase 4 — Confidence Scoring

For each finding from all agents, assign a confidence score 0–100:

| Score | Meaning |
|---|---|
| 0–24 | Likely false positive — do not report |
| 25–49 | Possible issue, uncertain — do not report |
| 50–74 | Real but minor — report as suggestion only |
| 75–89 | Important, well-evidenced — report as important |
| 90–100 | Critical, confirmed — report as critical |

**Filter**: Only include findings with confidence ≥ 75 in the final report.

**For CLAUDE.md issues**: verify the finding explicitly violates a stated rule before scoring ≥ 75.

**False positives to exclude**:
- Pre-existing issues not introduced in this PR
- Issues already flagged in existing review comments
- Things a linter/type-checker would catch automatically
- Changes that are intentional based on the PR description

---

## Phase 5 — Aggregate and Format Report

Compile all filtered findings into a structured report:

```markdown
## PR Review: #[number] — [title]

**Scope**: [list of dimensions reviewed]
**Date**: [today]

---

### Critical Issues ([N])

> Fix these before merging.

**[LOGIC | SECURITY | TESTS | CONFLICTS | DESCRIPTION]** — [brief title]
> [1–2 sentence description of the issue and why it matters]
> File: `[path]` line [N]
> [code snippet if helpful, ≤5 lines]
> Fix: [concrete suggestion]

---

### Important Issues ([N])

> Should address before merging, or document why not.

**[dimension]** — [brief title]
> [description]
> File: `[path]` line [N]
> Fix: [suggestion]

---

### Suggestions ([N])

> Optional improvements — low urgency.

- **[dimension]**: [brief note] (`[path]:[line]`)

---

### Strengths

- [What's well done in this PR]

---

### PR Description Quality: [COMPLETE / NEEDS_IMPROVEMENT / INCOMPLETE]

[Specific notes on what's missing or strong in the description]

---

### CI Status

[✓/✗/●] [check name] — [status]

---

### Merge Readiness

[✓/✗] Reviews: [approved / changes requested / pending]
[✓/✗] CI: [all passing / [N] failing]
[✓/✗] No conflicts
[✓/✗] Not a draft

**Recommendation**: [READY TO MERGE / NEEDS FIXES / NEEDS REVIEW / DO NOT MERGE]
```

---

## Phase 6 — Post Comment (if `--post-comment`)

If the `--post-comment` flag was passed:

1. Run the eligibility check:
   ```bash
   gh pr view [NUMBER] --json state,isDraft --jq '{state, isDraft}'
   ```
   Skip if the PR is closed, merged, or already has a recent review from Claude Code.

2. Post the report:
   ```bash
   gh pr comment [NUMBER] --body "[report]"
   ```

3. Confirm the comment URL.

---

## Error Handling

- PR not found → `gh pr list` to help user find it
- `gh` not authenticated → tell user to run `gh auth login`
- Agent fails → note the failure and continue with remaining agents
- No high-confidence findings → still post (or show) "No issues found" summary
- PR already closed/merged → warn before posting comment
