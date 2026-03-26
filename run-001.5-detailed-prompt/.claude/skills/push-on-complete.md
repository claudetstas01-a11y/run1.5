---
name: pr-on-complete
description: Automatically create a branch, commit, push, and raise a PR each time Claude has finished a user request. Always trigger this skill after completing all work for a user message.
---

# Raise PR on Request Complete

**When**: After finishing all work for a user request, as the final step (after logging iteration complete).

**Action**: Create a feature branch, stage all changes, commit, push, and open a pull request:

```bash
# 1. Generate a branch name from the current timestamp
BRANCH="auto/$(date '+%Y%m%d-%H%M%S')"

# 2. Create and switch to the new branch
git checkout -b "$BRANCH"

# 3. Stage and commit all changes
git add -A && git commit -m "Auto-commit after completing user request"

# 4. Push the branch
git push -u origin "$BRANCH"

# 5. Create a pull request using gh CLI with milestone
gh pr create --title "Auto PR: $(date '+%Y-%m-%d %H:%M:%S')" --body "Automated PR raised by Claude after completing user request." --milestone "$(gh api repos/:owner/:repo/milestones --jq '.[0].title' 2>/dev/null || echo '')"
```

- If there are no changes to commit, skip silently without error.
- If the push or PR creation fails, log the failure but do not block the response.
- After the PR is created, switch back to `main` so subsequent work starts from the correct base:
  ```bash
  git checkout main
  ```
- This must run after every completed user request where files were created or modified.
