---
tags:
  - git
  - cheatsheet
---

# Git cheat sheet

Covers exam topic [2.1](../2-infrastructure-as-code/git.md).

| Task | Command |
|---|---|
| Merge a branch into the current one | `git merge feature` |
| Squash a branch into one commit | `git merge --squash feature`, then `git commit` |
| Abandon a conflicted merge | `git merge --abort` |
| Copy one commit onto this branch | `git cherry-pick <sha>` |
| Create and switch to a branch | `git checkout -b feature` |
| Restore a file from another branch | `git checkout main -- file.yml` |
| Undo a commit with a new commit | `git revert <sha>` |

## Reset modes

| Mode | Moves the branch | Staging area | Working files |
|---|---|---|---|
| `--soft` | Yes | Kept | Kept |
| `--mixed` (default) | Yes | Reset | Kept |
| `--hard` | Yes | Reset | Reset |

!!! tip "Reset or revert?"
    Use `revert` on commits you have already pushed. `reset` rewrites history, so keep it for local commits.
