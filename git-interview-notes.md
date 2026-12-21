# Git Interview Notes

## 1. What is Git?

Git is a distributed version control system used to track changes in source code. It helps multiple developers collaborate on the same project.

## 2. What is GitHub?

GitHub is a cloud-based platform used to host Git repositories and collaborate with developers.

## 3. What is the difference between Git and GitHub?

| Git | GitHub |
|---|---|
| Version control tool | Cloud-based hosting platform |
| Works locally on your computer | Hosts remote repositories |
| Tracks code changes | Helps developers collaborate |

## 4. `git fetch` vs `git pull`

### 1. `git fetch`

- Downloads the latest changes from the remote repository.
- Does not merge those changes into your current branch.
- Your local working files remain unchanged.
- You can review the changes before merging.

### 2. `git pull`

- Downloads the latest changes from the remote repository.
- Automatically integrates them into your current branch (usually by merge, or by rebase if configured).

## 5. `git merge` vs `git rebase`

Suppose you and your teammate are working on the same project.

- You are working on the `feature` branch.
- Your teammate is working on the `main` branch.
- Your teammate has pushed new changes to the `main` branch.

Now you have two options:

1. **Merge:** Combine the latest changes from the `main` branch into your `feature` branch.
2. **Rebase:** Apply your `feature` branch commits on top of the latest commits from the `main` branch.

### Git Merge

Git Merge combines changes from two branches. It preserves the existing commit history and may create a merge commit.

Example:

```bash
git checkout feature
git merge main
```

### Git Rebase

Git Rebase reapplies your branch's commits on top of another branch's latest commits. It creates a cleaner, linear commit history by rewriting commit history.

Example:

```bash
git checkout feature
git rebase main
```

### Merge diagram

![Git merge diagram](git-merge-diagram.webp)

### Rebase diagram

![Git rebase diagram](git-rebase-diagram.webp)

## 6. What is a Git Commit?

A Git commit is a snapshot of changes saved in the Git repository. Each commit has a unique ID and a message describing the changes.

Example:

```bash
git add .
git commit -m "Added login page"
```

## 7. What is Git Reset?

Git Reset is used to move the current branch back to a previous commit. It can remove commits from the current branch history.

### Real-time example

Suppose I am working on a project and I have created three commits:

1. Created a login page.
2. Added a signup page.
3. Added a payment page.

Now, I realize that my third commit (payment page) contains incorrect code. I can use Git Reset to move the branch back by one commit.

```bash
git reset --soft HEAD~1
```

This removes the latest commit from the current branch history but keeps its changes staged.

### Types of Git Reset

| Command | What it does |
|---|---|
| `git reset --soft HEAD~1` | Removes the latest commit; changes remain staged. |
| `git reset --mixed HEAD~1` | Removes the latest commit; changes remain unstaged. This is the default reset mode. |
| `git reset --hard HEAD~1` | Removes the latest commit and discards the associated tracked working-tree changes. |

**Important:** Use `git reset --hard` carefully because it can permanently discard uncommitted changes. Avoid rewriting history on shared branches unless the team has coordinated it.

## 8. What is Git Revert?

Git Revert is used to undo the changes made by a previous commit by creating a new commit. It does not remove the original commit from the existing history.

### Real-time example

Suppose I have pushed incorrect code to GitHub. Instead of removing the previous commit from history, I can use:

```bash
git revert HEAD
```

Git creates a new commit that reverses the changes made by the latest commit.

### Git Reset vs Git Revert

| Git Reset | Git Revert |
|---|---|
| Moves the branch back to an earlier commit. | Creates a new commit to undo an earlier commit's changes. |
| Rewrites the current branch history. | Preserves the existing commit history. |
| Mostly used for local, unpublished commits. | Preferred for changes already pushed to shared branches. |

## Quick Revision

- **Git:** Tracks changes in source code.
- **GitHub:** Hosts Git repositories online and supports collaboration.
- **`git fetch`:** Downloads remote changes without integrating them into the current branch.
- **`git pull`:** Downloads and integrates remote changes into the current branch.
- **Git Merge:** Combines branch changes and preserves branch history.
- **Git Rebase:** Reapplies commits on top of another branch to create linear history.
- **Git Commit:** Saves a snapshot of changes in the repository.
- **Git Reset:** Moves the branch back and can remove commits from its current history.
- **Git Revert:** Undoes a commit by creating a new commit.

> **Interview tip:** Use Reset mainly for local, unpublished commits. Use Revert when you need to undo changes already shared with others.
