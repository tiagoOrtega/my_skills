---
name: pr-manage
description: Manage pull request content. Use this skill when the user wants to create a PR, update PR title/body/labels/reviewers, preview a PR description draft, or review a PR's current status and merge readiness.
argument-hint: [create|update|draft|review] [pr-number]
allowed-tools: Bash(gh pr create:*), Bash(gh pr edit:*), Bash(gh pr view:*), Bash(gh pr list:*), Bash(gh pr diff:*), Bash(gh label list:*), Bash(gh repo view:*), Bash(git log:*), Bash(git diff:*), Bash(git status:*), Bash(git branch:*), Bash(git remote:*), Read, Glob
---

# PR Content Manager

Comprehensive pull request content management for the current repository.

**Invoked with:** `$ARGUMENTS`

---

## Step 1 — Gather Context

Before any action, run these commands to understand the current state:

1. `git branch --show-current` — get the current branch name
2. `git status --short` — check for uncommitted changes
3. `git log origin/HEAD..HEAD --oneline 2>/dev/null || git log --oneline -5` — list commits ahead of base
4. `gh pr view --json number,title,state,url,body,labels,reviewRequests,assignees,isDraft 2>/dev/null` — check if a PR already exists for this branch

---

## Step 2 — Route to Subcommand

Parse `$ARGUMENTS` to identify the subcommand:

| Arguments | Action |
|-----------|--------|
| `create` | Create a new PR with AI-generated description |
| `update [NUMBER]` | Update an existing PR's content |
| `draft` | Generate a description preview without creating the PR |
| `review [NUMBER]` | Summarize PR status and merge readiness |
| (empty) | Smart mode — detect context and recommend the right action |

---

## Subcommand: `create`

**Goal**: Create a well-structured pull request.

1. **Check for existing PR** — if one already exists for this branch, offer `update` instead.

2. **Analyze changes**:
   - `git diff origin/HEAD..HEAD --stat` — list changed files
   - `git log origin/HEAD..HEAD --pretty=format:"%s"` — read commit messages
   - Read root `CLAUDE.md` if it exists for project conventions

3. **Classify the change type** from commits and diff:
   - `feat` — new functionality
   - `fix` — bug correction
   - `refactor` — restructuring without behavior change
   - `docs` — documentation only
   - `test` — test additions or changes
   - `chore` / `ci` — build, tooling, infrastructure
   - `perf` — performance improvement

4. **Generate PR title** — format: `type: concise imperative description (≤72 chars)`
   Good examples: `fix: prevent crash when config file is missing`, `feat: add CSV export to reports page`

5. **Generate PR body** using this template, filling each section with real content:

```markdown
## Summary

[2–3 sentences: what this PR does and why. Explain the problem being solved, not just the solution.]

## Changes

[Bullet list of key changes. Group related items. Be specific — mention file names or components when helpful.]
- 

## Type of Change

- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (causes existing functionality to behave differently)
- [ ] Refactor (code restructuring, no behavior change)
- [ ] Documentation update
- [ ] CI / tooling / configuration

## Test Plan

[Concrete steps to verify this works correctly. Include edge cases.]
- [ ] 

## Related Issues

<!-- Closes #NUMBER or Fixes #NUMBER -->

---
🤖 Generated with [Claude Code](https://claude.ai/code)
```

6. **Suggest labels**: run `gh label list --json name,description` and match the detected change type to available labels.

7. **Create the PR**: run `gh pr create --title "[title]" --body "[body]"` with any applicable `--label`, `--reviewer`, or `--draft` flags.

8. **Confirm** by showing the PR URL after creation.

---

## Subcommand: `update [NUMBER]`

**Goal**: Update specific fields of an existing PR.

1. **Load current PR**: `gh pr view [NUMBER] --json number,title,body,labels,assignees,reviewRequests,isDraft`

2. **Display what can be changed** and ask the user what they want to update:
   - Title
   - Body (full rewrite, section-by-section edit, or "regenerate from commits")
   - Labels (add/remove from `gh label list`)
   - Reviewers (add/remove)
   - Assignees (add/remove)
   - Draft ↔ ready status

3. **Body update modes**:
   - `regenerate` — re-run the `create` generation workflow on the current commits
   - `improve` — enhance the existing body (fill empty sections, improve clarity)
   - User-provided text — use directly

4. **Apply changes** using `gh pr edit [NUMBER]` with the appropriate flags:
   - `--title "..."` — update title
   - `--body "..."` — replace full body
   - `--add-label "..."` / `--remove-label "..."` — manage labels
   - `--add-reviewer "..."` / `--remove-reviewer "..."` — manage reviewers
   - `--add-assignee "..."` / `--remove-assignee "..."` — manage assignees
   - `--draft` / `--ready` — toggle draft status

5. **Confirm** by showing updated PR URL.

---

## Subcommand: `draft`

**Goal**: Preview a PR description before committing to it.

1. Follow the full `create` workflow (steps 2–6) to generate title, body, and label suggestions.

2. Output the result as a formatted preview:

```
╔══════════════════════════════════════╗
  PR DRAFT PREVIEW
╚══════════════════════════════════════╝

TITLE:
  [generated title]

BODY:
[generated body]

SUGGESTED LABELS: [labels or "none found"]
```

3. Ask the user what to do next:
   - Create this PR as-is
   - Edit a specific section (title, summary, changes, test plan)
   - Create as draft PR
   - Cancel

---

## Subcommand: `review [NUMBER]`

**Goal**: Assess a PR's content quality and merge readiness.

1. **Fetch full PR data**:
   ```
   gh pr view [NUMBER] --json number,title,body,state,isDraft,mergeable,reviewDecision,statusCheckRollup,comments,reviews,labels,assignees,reviewRequests,url
   ```

2. **Evaluate content quality**:
   - Title: descriptive and ≤72 chars?
   - Body: non-empty Summary, Changes, Test Plan sections?
   - Labels: at least one label set?
   - Reviewers: at least one reviewer assigned?

3. **Check merge readiness**:
   - Reviews: approved / changes requested / awaiting review
   - CI checks: all passing / some failing / pending
   - Mergeable: yes / no (conflicts)
   - Draft: yes / no

4. **Output status report**:

```
╔══════════════════════════════════════╗
  PR #[NUMBER]: [title]
╚══════════════════════════════════════╝

Content Quality:
  [✓/✗] Title is descriptive
  [✓/✗] Body has Summary section
  [✓/✗] Body has Test Plan section
  [✓/✗] Labels assigned
  [✓/✗] Reviewers assigned

Merge Readiness:
  [✓/✗] Reviews: [approved / pending / changes requested]
  [✓/✗] CI: [passing / failing / pending]
  [✓/✗] No merge conflicts
  [✓/✗] Not a draft

URL: [url]
```

5. Suggest specific actions if anything is incomplete.

---

## Smart Mode (No Arguments)

When called with no arguments:

1. Check if on main/master → list recent open PRs with `gh pr list`
2. If there's an open PR for this branch → recommend `review` to check readiness
3. If there are commits ahead of base but no PR → recommend `create` or `draft`
4. If the branch is clean and up-to-date → explain that there's nothing to do

Always explain the recommendation and wait for confirmation before acting.

---

## PR Writing Best Practices

Apply these when generating any PR content:

- **Title**: Start with an imperative verb. Be specific. Max 72 chars. No period at the end.
- **Summary**: Explain the *why* (what problem does this solve?), not just the *what*.
- **Changes**: Use bullet points. Group related changes. Name specific files or components.
- **Test plan**: Give concrete verification steps — not "manually tested" but *how*.
- **Breaking changes**: Always call these out prominently at the top of the body.
- **Issue links**: Always try to link related issues with `Closes #N` or `Fixes #N`.

---

## Error Handling

- **`gh` not authenticated**: tell the user to run `gh auth login` first
- **Not in a git repo**: inform the user; this skill requires a git repository
- **On main/master with `create`**: warn the user and ask for explicit confirmation
- **No commits ahead of base**: warn that the branch has no changes to PR
- **PR number not found**: show available open PRs with `gh pr list`
