# Task 1: History Inspection Findings

## Commit History Overview

```
* 9f1242c feat: add login feature files       (feature/login)
| * 6001e5a add api key to config             (main)
| * 806a2c4 update todo list                  (main)
|/  
* 0fb1d21 quick fix                           (shared)
* 25ab8f0 chore: initial project setup        (shared)
```

## Issues Found

### 1. Mixed Commit — `0fb1d21` ("quick fix")
- **Problem:** This commit modifies three unrelated files: `notes.txt` (meeting notes update), `todo.txt` (todo update), and `config.txt` (new config file). These are three separate concerns bundled into one vague commit.
- **Fix:** Split into at least 3 logical commits using interactive rebase (Task 2).

### 2. Incorrect Content — `806a2c4` ("update todo list")
- **Problem:** This commit adds `- Delete production database` to `todo.txt`, which is clearly incorrect/dangerous content that should never have been committed.
- **Fix:** Revert this commit with `git revert` to create a new undo commit without rewriting history (Task 3).

### 3. Leaked Secret — `6001e5a` ("add api key to config")
- **Problem:** This commit hardcodes a real-looking API key (`sk-prod-4a8f2c91b3e6d047a1c5f8b2e9d3a7c4`) directly in `config.txt`. Secrets must never be committed to version control.
- **Fix:** Remove the secret from the working tree and document production remediation steps (Task 5).
