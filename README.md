# Broken Repo — Fix Writeup

## Task 1: History Inspection

Used `git log --oneline --all --graph` and `git show <hash>` to inspect each commit. Found three issues:

- **`0fb1d21` ("quick fix")** — Mixed unrelated changes across `notes.txt`, `todo.txt`, and `config.txt` in a single vague commit.
- **`806a2c4` ("update todo list")** — Introduced `- Delete production database` into `todo.txt`, clearly incorrect content.
- **`6001e5a` ("add api key to config")** — Hardcoded a real-looking API key (`sk-prod-...`) directly in `config.txt`.

See `TASK1_FINDINGS.md` for the full breakdown.

---

## Task 2: Splitting the Mixed Commit

Used `git rebase -i 25ab8f0` with `edit` on the "quick fix" commit. Once paused at that commit, ran `git reset HEAD~1` to unstage all its changes, then created three separate, logical commits:

```
docs: add Q3 planning to meeting notes
chore: add staging deployment to todo list
chore: add application config file
```

**Why interactive rebase?** It lets you rewrite local history cleanly without touching anything else in the branch. The result is a readable, reviewable commit sequence.

---

## Task 3: Fixing the Mistake Safely

Used `git revert <hash>` to undo the bad `todo.txt` commit. This creates a new commit that reverses the change, rather than rewriting history.

**Why revert and not reset?**
- `git reset` rewrites history — dangerous on any branch others might have pulled.
- `git revert` is safe for shared/public branches: it adds a transparent "undo" commit that teammates can see and understand.
- The commit timeline stays intact and auditable.

---

## Task 4: Merge Conflict Resolution

Merged `feature/login` into `main`. Conflicts were in `notes.txt` (both branches added a bullet point) and `config.txt` (feature branch had no secret, main did).

Resolution:
- **`notes.txt`**: Kept both bullet points — both were valid additions.
- **`config.txt`**: Kept main's version (secrets cleanup handled in Task 5).

Committed with a clear message describing what was preserved.

---

## Task 5: Removing Leaked Secrets

Replaced the hardcoded `API_KEY` and `DATABASE_URL` values in `config.txt` with environment variable placeholders (`${API_KEY}`, `${DATABASE_URL}`) and committed the fix.

**In a real production scenario, I would:**

1. **Immediately rotate/revoke the leaked key** with the API provider — assume it's compromised the moment it hits any remote.
2. **Rewrite git history** using `git filter-repo --path config.txt --invert-paths` (or a targeted string replacement) to scrub the secret from all commits.
3. **Force-push** to all remotes after coordinating with the team (everyone must re-clone or hard-reset).
4. **Scan for other leaks** using tools like `truffleHog` or `gitleaks` across the full history.
5. **Add a pre-commit hook** or CI secret scanning (e.g. GitHub secret scanning, GitGuardian) to prevent future leaks.
6. **Move secrets to a secrets manager** (AWS Secrets Manager, HashiCorp Vault) and inject at runtime.

---

## Task 6: Rebase vs Merge — Why Rebase?

Ran `git checkout feature/login && git rebase main`.

**Chose rebase because:**
- `feature/login` was a personal/feature branch, not shared with other developers — rebasing is safe here.
- Rebase produces a linear, cleaner history without merge commits cluttering the log.
- It makes it easier to review the feature branch's commits in isolation during code review.
- Merge would have created an extra "merge commit" that adds noise without adding information.

**When I'd choose merge instead:**
- On long-lived shared branches where others have already pulled — rewriting hashes causes divergence.
- When you want to preserve the explicit record that a branch was integrated at a specific point.

---

## Task 7: Recovering the Lost Commit (Bonus)

The lost commit (`930f88c`, "feat: add password reset to login") was found by running:

```bash
git reflog show feature/login
```

This revealed the `reset: moving to HEAD~1` entry and the commit hash that existed before the reset. Git's reflog tracks all HEAD movements for ~90 days, making "lost" commits recoverable as long as they were committed (even if no branch points to them).

Recovered with:

```bash
git cherry-pick 930f88c
```

The lost commit added `- Password reset flow` to `login.txt`.

---

## How to Avoid These Issues on a Team

- **Commit hygiene**: Use atomic commits — one logical change per commit with a meaningful message following Conventional Commits (`feat:`, `fix:`, `chore:`, etc.).
- **Pre-commit hooks**: Use `pre-commit` with hooks for secret scanning (e.g. `detect-secrets`) and linting.
- **Branch protection rules**: Require PR reviews before merging to main; disallow force pushes to protected branches.
- **CI secret scanning**: Enable GitHub secret scanning or add `gitleaks` to your CI pipeline.
- **`.gitignore` + `.env` pattern**: Keep secrets in `.env` files that are gitignored. Commit only `.env.example` with placeholder values.
- **Code review discipline**: Reviewers should look out for secrets, mixed commits, and unclear messages.

---

## Final Repository State

```
main
├── chore: initial project setup
├── docs: add Q3 planning to meeting notes       (split from "quick fix")
├── chore: add staging deployment to todo list   (split from "quick fix")
├── chore: add application config file           (split from "quick fix")
├── update todo list                             (bad commit — reverted below)
├── add api key to config
├── docs: add task 1 history inspection findings
├── Revert "update todo list"                    (Task 3 fix)
├── merge: resolve conflicts between main and feature/login  (Task 4)
└── fix: remove hardcoded secrets from config    (Task 5)

feature/login
├── ...main history...
├── feat: add login feature files
└── feat: add password reset to login            (Task 7 — recovered)
```
