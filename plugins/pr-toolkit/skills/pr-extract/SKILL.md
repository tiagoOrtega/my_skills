---
name: pr-extract
description: Extract all PR data — commits, changed files, diffs, comments, inline review threads, merge conflicts, CI checks, and review status. Use when the user wants to inspect a PR in detail or when preparing data for a PR review.
argument-hint: [pr-number]
allowed-tools: Bash(gh pr view:*), Bash(gh pr diff:*), Bash(gh pr checks:*), Bash(gh pr list:*), Bash(gh api:*), Bash(gh repo view:*), Bash(git log:*), Bash(git diff:*), Bash(git status:*), Bash(git branch:*)
---

# PR Data Extractor

Extract and present all relevant data from a pull request in a structured format.

**PR Number:** $ARGUMENTS

---

## Step 1 — Resolve PR Target

If `$ARGUMENTS` is empty:
- Run `gh pr view --json number,url` to find the PR for the current branch
- If no PR found, run `gh pr list --limit 10` and ask the user which PR to inspect
- If `$ARGUMENTS` is a number, use it directly as the PR number

---

## Step 2 — Extract PR Metadata

Run the following command to fetch core PR fields:

```bash
gh pr view $ARGUMENTS --json \
  number,title,body,author,createdAt,updatedAt,state,isDraft,\
  baseRefName,headRefName,headRefOid,\
  mergeable,mergeStateStatus,\
  labels,assignees,reviewRequests,milestone,\
  reviewDecision,reviews,latestReviews,\
  commits,files,comments,\
  statusCheckRollup,url
```

---

## Step 3 — Fetch Inline Review Comments

Run the GitHub API to get file-level review comment threads:

```bash
gh api repos/{owner}/{repo}/pulls/$ARGUMENTS/comments \
  --jq '[.[] | {path, line, body, user: .user.login, created_at, diff_hunk}]'
```

To get `{owner}/{repo}`, run: `gh repo view --json nameWithOwner --jq .nameWithOwner`

---

## Step 4 — Fetch Full Diff

Run:
```bash
gh pr diff $ARGUMENTS
```

If the diff is very large (>500 lines), truncate and note the total size.

---

## Step 5 — Fetch CI Checks

Run:
```bash
gh pr checks $ARGUMENTS
```

---

## Step 6 — Format and Present

Present the extracted data using this structure:

```
╔══════════════════════════════════════════════════════════╗
  PR #[number]: [title]
  @[author.login] | [state][isDraft: " (DRAFT)" or ""] | [createdAt]
  [baseRefName] ← [headRefName]
╚══════════════════════════════════════════════════════════╝

━━━ METADATA ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

URL:       [url]
Labels:    [labels[].name joined by ", " or "none"]
Assignees: [assignees[].login joined by ", " or "none"]
Reviewers: [reviewRequests[].login joined by ", " or "none"]
Milestone: [milestone.title or "none"]
Mergeable: [mergeable] | [mergeStateStatus]
Review:    [reviewDecision or "no decision yet"]

━━━ DESCRIPTION ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[body — full PR description]

━━━ COMMITS ([N] total) ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[For each commit: abbreviatedOid | messageHeadline | author.name]
  abc1234  feat: add CSV export           Alice
  def5678  fix: handle empty dataset      Alice

━━━ CHANGED FILES ([N] files | +[totalAdditions] −[totalDeletions]) ━━━━━━━━━━

[For each file: additions/deletions | path]
  +12 −3   src/export/csv.ts
  +45 −0   src/export/csv.test.ts
  +2  −1   src/index.ts

━━━ MERGE STATUS ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Mergeable:    [MERGEABLE / CONFLICTING / UNKNOWN]
Merge state:  [CLEAN / DIRTY / BLOCKED / BEHIND / UNSTABLE / HAS_HOOKS / UNKNOWN]

[If CONFLICTING: list the conflicting files identified from the diff]

━━━ REVIEWS ([N] reviews) ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[For each review: author | state | submittedAt]
  @bob     APPROVED          2024-01-15 10:23
  @carol   CHANGES_REQUESTED 2024-01-15 09:45

━━━ INLINE REVIEW COMMENTS ([N] comments) ━━━━━━━━━━━━━━━

[Group by file path]
  src/export/csv.ts
    Line 23 (@bob): "This doesn't handle the case where headers is null."
    ┌ diff_hunk context ┐
    │ ...               │
    └───────────────────┘

  src/index.ts
    Line 8 (@carol): "Import order doesn't match our conventions."

━━━ DISCUSSION COMMENTS ([N] comments) ━━━━━━━━━━━━━━━━━━

[For each comment: @author | createdAt | body (truncated to 200 chars)]
  @alice (2024-01-15): "This approach handles the edge case..."
  @bob   (2024-01-15): "LGTM but we should also consider..."

━━━ CI CHECKS ([N] checks) ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[For each check: status indicator | check name | conclusion]
  ✓  unit-tests            pass
  ✓  lint                  pass
  ✗  e2e-tests             failure
  ●  deploy-preview        pending

━━━ DIFF ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Full diff output, or first 500 lines with note if truncated]
```

---

## Step 7 — Summary Flags

After the structured output, append a brief flags section to highlight items that need attention:

```
━━━ FLAGS ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[✗] MERGE CONFLICTS — branch cannot be merged cleanly
[✗] FAILING CI — [N] checks failed
[!] UNRESOLVED REVIEW THREADS — [N] threads need attention
[!] CHANGES REQUESTED — @[reviewer] requested changes
[!] DRAFT PR — not yet marked as ready
[✓] APPROVED — @[reviewers] approved
```

Only show flags that are relevant (skip ✓ lines if everything is clean).

---

## Error Handling

- PR not found → list open PRs with `gh pr list`
- `gh` not authenticated → tell user to run `gh auth login`
- API rate limit → note the limit and suggest waiting
- Large diff → show first 500 lines, note total line count
