# GitHub

#git #github #devops

---

## Git vs GitHub

- **Git** — the version control tool on your machine
- **GitHub** — a hosting service for Git repositories (remote copy, collaboration, pull requests, issues, CI)

Same idea as before: every clone has the full history. GitHub is just a shared remote that everyone syncs with.

```
Local repo  <--- push / pull / fetch --->  Remote repo (GitHub)
```

## Authentication: SSH Key Setup

Use the SSH keys from the SSH notes. Avoids typing passwords/tokens.

```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub              # copy this (public key only)
```

GitHub: **Settings -> SSH and GPG keys -> New SSH key** -> paste.

```bash
ssh -T git@github.com                   # test the connection
# Hi username! You've successfully authenticated...
```

> HTTPS remotes work too but need a **Personal Access Token** instead of a password (GitHub no longer accepts account passwords for git operations).

## Remotes

A remote is a named URL for another copy of the repo. The default name is `origin`.

```bash
git remote -v                                    # list remotes
git remote add origin git@github.com:user/repo.git   # add a remote
git remote set-url origin <new-url>                  # change URL (e.g. HTTPS -> SSH)
git remote rename origin upstream                      # rename
git remote remove origin                                 # remove
```

## Clone

Copies a remote repo (full history) to your machine and sets up `origin` automatically.

```bash
git clone git@github.com:user/repo.git             # SSH
git clone https://github.com/user/repo.git           # HTTPS
git clone git@github.com:user/repo.git mydir           # into a custom folder name
git clone --depth 1 <url>                                # shallow clone (latest commit only, faster)
```

## Push: Send Local Commits to GitHub

```bash
git push origin main                  # push main to origin
git push -u origin main                 # -u sets upstream; afterwards just `git push`
git push -u origin feature/login          # push a new branch
git push origin --delete feature/login      # delete a remote branch
```

- First push of a new local repo: create an **empty** repo on GitHub, add it as `origin`, then `git push -u origin main`.
- Push is rejected if the remote has commits you don't have. Pull first.

## Fetch vs Pull

```bash
git fetch origin            # download new commits/branches, does NOT change your files
git pull                      # fetch + merge into current branch
git pull --rebase               # fetch + rebase instead of merge (cleaner history)
```

|Command|Touches your working files?|
|---|---|
|`git fetch`|No (safe, just updates `origin/*` references)|
|`git pull`|Yes (fetch + merge/rebase)|

Safe habit: `git fetch`, inspect, then merge.

```bash
git fetch origin
git log main..origin/main --oneline       # what's new on the remote
git diff main origin/main                   # how it differs
git merge origin/main                         # integrate when ready
```

## Tracking Branches

A local branch can "track" a remote branch so `git push`/`git pull` know where to go.

```bash
git branch -vv                              # show local branches and what they track
git branch --set-upstream-to=origin/main main
git switch feature/login                      # auto-creates a tracking branch if origin/feature/login exists
git status                                      # "Your branch is ahead of / behind 'origin/main' by N commits"
```

## Typical Daily Workflow

```
1. git switch main && git pull                 # start from latest main
2. git switch -c feature/my-change               # new branch
3. ...edit, git add, git commit...
4. git push -u origin feature/my-change           # publish branch
5. open a Pull Request on GitHub
6. review -> approve -> merge
7. git switch main && git pull                      # sync merged result
8. git branch -d feature/my-change                    # cleanup local
   git push origin --delete feature/my-change           # cleanup remote (GitHub can auto-delete)
```

## Pull Requests (PRs)

A PR asks to merge one branch into another, with review and discussion.

- Created on GitHub after pushing a branch (**Compare & pull request**)
- Contains: title, description, commits, file diffs, comments, checks
- Reviewers can comment, **Approve**, or **Request changes**
- Fix feedback by pushing more commits to the same branch; the PR updates automatically

**Merge options** (map to Git commands from the merging notes):

|GitHub button|Git equivalent|Result|
|---|---|---|
|Create a merge commit|`git merge --no-ff`|Full history + merge commit|
|Squash and merge|`git merge --squash`|One clean commit on main|
|Rebase and merge|rebase + fast-forward|Linear history|

Good PR habits: small focused PRs, clear title, explain _why_, link the issue (`Fixes #12` auto-closes issue 12 on merge).

## Forks (Contributing to Repos You Don't Own)

A **fork** is your own GitHub copy of someone else's repo.

```
upstream (original)  --fork-->  origin (your fork)  --clone-->  local
```

```bash
git clone git@github.com:YOU/project.git
git remote add upstream git@github.com:ORIGINAL/project.git
git fetch upstream
git switch main && git merge upstream/main         # keep your fork's main up to date
git switch -c fix/typo                                 # work on a branch
git push -u origin fix/typo                              # then open a PR from your fork to upstream
```

## Issues, README and Other Repo Files

- **Issues** — track bugs/tasks/ideas; assign, label, link from PRs
- **README.md** — the repo's front page (what it is, how to install/run)
- **.gitignore** — files Git should not track
- **LICENSE** — what others may do with your code
- **CODEOWNERS / templates** — auto-request reviewers, standardise PRs/issues

## Branch Protection (Repo Settings)

Rules for important branches like `main`:

- Require a pull request before merging
- Require approvals / passing status checks
- Block force pushes and deletion
- Keeps `main` stable; standard in teams

## GitHub CLI (`gh`)

```bash
gh auth login                              # authenticate
gh repo clone user/repo
gh repo create myrepo --public --source=. --push     # create + push current folder
gh pr create --fill                          # open a PR from current branch
gh pr list
gh pr checkout 42                              # check out PR #42 locally
gh pr merge 42 --squash
gh issue list
```

## GitHub Actions (Preview)

CI/CD built into GitHub. Workflows are YAML files in `.github/workflows/`, triggered by events (push, PR, schedule).

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "run tests here"
```

Results show as checks on the PR. Connects directly to DevOps pipelines.

## Security Basics

- **Never commit secrets** (`.env`, API keys, private keys). Add them to `.gitignore` _before_ the first commit.
- If a secret is pushed, **rotate it immediately**. Deleting the file in a later commit does not remove it from history.
- Prefer SSH keys or tokens with minimal scopes; enable 2FA on your account.
- Never put your **private** key (`id_ed25519`) on GitHub, only the `.pub`.

## Common Errors

|Error|Cause / Fix|
|---|---|
|`Permission denied (publickey)`|SSH key not added to GitHub, or wrong key/agent. Test with `ssh -T git@github.com`, `ssh -vT git@github.com`|
|`rejected ... (non-fast-forward)` / `fetch first`|Remote has commits you lack. `git pull --rebase` (or `git pull`), then push|
|`fatal: remote origin already exists`|Use `git remote set-url origin <url>`|
|`no upstream branch`|`git push -u origin <branch>`|
|`Authentication failed` (HTTPS)|Use a Personal Access Token, not your password|
|Merge conflict on pull|Resolve like any merge conflict, `git add`, `git commit` (or `git rebase --continue`)|
|Pushed to wrong branch/secret leaked|Don't force-push blindly on shared branches; revert, rotate secrets|

> `git push --force` overwrites remote history. If you must, use `git push --force-with-lease` (refuses if someone else pushed) and never on shared branches like `main`.

---

## Practice Problems

- [ ] Generate an ed25519 key, add the `.pub` to GitHub, confirm with `ssh -T git@github.com`
- [ ] Create an empty repo on GitHub, `git remote add origin ...`, `git push -u origin main`
- [ ] `git clone` a repo via SSH and run `git remote -v`
- [ ] Make a commit on GitHub's web editor, then run `git fetch` and `git log main..origin/main` before pulling
- [ ] Compare `git pull` vs `git pull --rebase` on a repo with diverged history
- [ ] Create `feature/test`, push with `-u`, open a Pull Request, and merge it with "Squash and merge"
- [ ] Delete the merged branch locally and on remote
- [ ] Fork any public repo, add `upstream`, and sync your fork's `main`
- [ ] Create an issue and close it from a PR using `Fixes #N`
- [ ] Add a `.github/workflows/ci.yml` that echoes a message and see the check run on a PR
- [ ] Turn on branch protection for `main` and try pushing directly (it should be blocked)

---
