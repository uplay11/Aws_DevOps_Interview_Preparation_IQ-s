# Git Interview Notes (Junior DevOps)

## Table of Contents
1. [What is Git?](#1-what-is-git)
2. [What is GitHub?](#2-what-is-github)
3. [Git vs GitHub](#3-git-vs-github)
4. [git fetch vs git pull](#4-git-fetch-vs-git-pull)
5. [git merge vs git rebase](#5-git-merge-vs-git-rebase)
6. [git reset](#6-git-reset)
7. [git revert](#7-git-revert)
8. [git reset vs git revert](#8-git-reset-vs-git-revert)

---

## 1. What is Git?

Git is a **distributed version control system** used to track changes in source code. It helps multiple developers collaborate on the same project.

---

## 2. What is GitHub?

GitHub is a **cloud-based platform** used to host Git repositories and collaborate with other developers.

---

## 3. Git vs GitHub

| Git | GitHub |
|-----|--------|
| Version control tool | Cloud-based hosting platform |
| Works locally | Hosts remote repositories |
| Tracks code changes | Helps developers collaborate |

---

## 4. git fetch vs git pull

### git fetch
- Downloads the latest changes from the remote repository.
- Does **not** merge those changes into your current branch.
- Your local working files remain unchanged.
- You can review the changes before merging.

```bash
git fetch origin
```

### git pull
- Downloads the latest changes from the remote repository.
- Automatically integrates them into your current branch (by merge, or by rebase if configured).

```bash
git pull origin main
```

> **Note:** `git pull` = `git fetch` + `git merge` (or `git rebase` with `git pull --rebase`).

---

## 5. git merge vs git rebase

### Scenario
- You are working on a **feature branch**.
- Your teammate is working on the **main branch**.
- Your teammate has pushed new changes to `main`.

Now you have two options:

1. **Merge:** Combine the latest changes from `main` into your feature branch.
2. **Rebase:** Apply your feature branch commits on top of the latest commits from `main`.

### git merge
- Creates a new **merge commit** with two parents.
- Preserves the full history exactly as it happened.
- Non-destructive: existing commits are not changed.

```bash
git checkout feature
git merge main
```

```
main:     A---B---C-------M
               \         /
feature:        D---E---
```

### git rebase
- Replays your commits on top of the target branch.
- Creates **new commits** (new hashes), giving a **linear history**.
- No merge commit.

```bash
git checkout feature
git rebase main
```

```
Before:   A---B---C   (main)
               \
                D---E (feature)

After:    A---B---C---D'---E'
```

### Key differences

| | Merge | Rebase |
|---|---|---|
| History | Preserved, branched | Rewritten, linear |
| Merge commit | Yes | No |
| Commit hashes | Unchanged | New ones created |
| Safety | Safe for shared branches | Risky on shared branches |
| Conflicts | Resolve once | May resolve per commit |

> **Golden rule:** Never rebase commits that have already been pushed and that others are working on.

### Short interview answer
> "Merge joins two branches with a merge commit and preserves history. Rebase moves my commits on top of another branch, giving a linear history but rewriting commit hashes. I use rebase to keep my own feature branch up to date and merge when integrating into shared branches like main."

---

## 6. git reset

`git reset` moves the current branch back to a previous commit and **removes later commits from the branch history**.

### Real-time example
Suppose I have created three commits:
1. Created a login page
2. Added a signup page
3. Added a payment page

Now I realize the third commit (payment page) contains incorrect code. I use `git reset` to go back to the previous commit.

```bash
git reset --soft HEAD~1    # remove commit, keep changes staged
git reset --mixed HEAD~1   # remove commit, keep changes unstaged (default)
git reset --hard HEAD~1    # remove commit AND discard changes
```

| Mode | Commit removed | Staging area | Working files |
|------|----------------|--------------|---------------|
| `--soft` | Yes | Kept | Kept |
| `--mixed` | Yes | Cleared | Kept |
| `--hard` | Yes | Cleared | **Deleted** |

> **Warning:** `--hard` permanently discards your changes. Avoid using `reset` on commits that are already pushed and shared.

---

## 7. git revert

`git revert` undoes the changes of a previous commit **without deleting the commit history**. It creates a **new commit** that reverses the old one.

### Real-time example
Suppose I pushed incorrect code to GitHub. Instead of deleting the previous commit, I use:

```bash
git revert HEAD
```

Git creates a new commit that reverses the previous changes, and the history stays intact.

---

## 8. git reset vs git revert

| | git reset | git revert |
|---|---|---|
| What it does | Moves branch back, removes commits | Adds a new commit that undoes changes |
| History | Rewritten | Preserved |
| Safe for pushed/shared code | No | **Yes** |
| Best used for | Local, unpushed mistakes | Undoing pushed commits |

### Short interview answer
> "I use `git reset` to undo commits locally before pushing. If the commit is already pushed and shared, I use `git revert` because it adds a new commit and doesn't rewrite history."

---

## Quick Command Cheat Sheet

```bash
git init                       # start a new repo
git clone <url>                # copy a remote repo
git status                     # check changes
git add .                      # stage changes
git commit -m "message"        # commit
git push origin main           # push to remote
git fetch                      # download remote changes
git pull                       # fetch + merge
git branch                     # list branches
git checkout -b feature        # create and switch branch
git merge feature              # merge a branch
git rebase main                # rebase onto main
git reset --soft HEAD~1        # undo last commit, keep changes
git revert HEAD                # undo last commit safely
git log --oneline              # compact history
```
