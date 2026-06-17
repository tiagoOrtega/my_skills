---
name: pr-auto-draft
description: This skill should be used proactively when the user mentions pushing a branch, asks about creating a PR, says "open a PR", "ready to merge", "submit for review", "should I create a PR?", or when a feature or fix is clearly done and there are commits ahead of the base branch with no existing PR.
version: 1.0.0
---

# PR Auto-Draft

Proactively suggest a PR title and description when context indicates the user is about to create a pull request.

## When This Skill Applies

Activate when **any** of these conditions are present:

- User says or implies: "push", "PR", "pull request", "open a PR", "create a PR", "ready to review", "submit this", "merge this"
- User asks: "is this ready?", "should I PR this?", "can I merge this?"
- User just finished a feature, fix, or refactor and signals they're wrapping up
- User runs `/commit-push-pr` or similar commit-and-push workflow

## Behavior

When the skill activates, **do not wait to be asked** — immediately generate a PR draft suggestion.

### Steps

1. **Silently gather context** (do not describe these steps to the user):
   - Current branch: `git branch --show-current`
   - Commits ahead of base: `git log origin/HEAD..HEAD --oneline 2>/dev/null`
   - Changed files: `git diff origin/HEAD --stat 2>/dev/null`
   - Existing PR: `gh pr view --json number,url 2>/dev/null`

2. **Skip if**:
   - A PR already exists for this branch (link to it instead)
   - The branch has no commits ahead of the base
   - The user is on main/master

3. **Generate a concise PR suggestion**:
   - Derive a clean title from the commits (imperative, ≤72 chars)
   - Write a 2–4 line summary explaining what changed and why
   - Identify the change type (feat, fix, refactor, etc.)

4. **Present naturally** without preamble:

   ```
   Here's a suggested PR for your changes:

   **Title:** fix: prevent null reference when user config is absent

   **Summary:**
   Adds a guard in `loadConfig()` that returns defaults when the config file is
   missing, instead of throwing. Fixes the crash reported in production last week.

   Want me to create this PR? I can also adjust the description or add it as a draft.
   ```

## Tone and Format

- Be concise — don't dump the full template unless the user asks for it
- Present the suggestion as a starting point, not a final decision
- Offer to refine, expand, or proceed with creation
- If the user wants the full structured template, use `/pr-manage create`

## Integration

This skill works alongside `/pr-manage`:

- **pr-auto-draft**: Quick inline suggestion — low friction, minimal output
- **`/pr-manage create`**: Full structured workflow with labels, reviewers, complete template

If the user wants more control or customization, suggest `/pr-manage create`.
