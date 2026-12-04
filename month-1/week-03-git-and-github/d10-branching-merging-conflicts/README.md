# d10 — Branching, Merging & Resolving Conflicts

| | |
| --- | --- |
| Session | 10 of 48 |
| Month | Month 1 |
| Week | Week 3 — Git & GitHub |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | Programming with Mosh |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d09 Git Fundamentals: Init, Commit, Status, Diff](../d09-git-init-commit-status-diff/README.md) · [Next: d11 Remote Repositories & GitHub Basics](../d11-remotes-and-github/README.md)

## Purpose

A branch is a pointer to a commit so two lines of work can exist before they are combined. This hour creates a conflict on purpose and resolves it by editing the file, not by deleting the branch.

## Outcomes

- Create a branch, commit on it, and switch back without losing the other commit.
- Merge a branch that does not conflict.
- Produce a conflict, read the markers, and complete the merge commit.
- Abort a merge you do not want to finish.

## Study

### Pointers

`git switch -c feature` points a new name at the current commit. Further commits move that name. `main` does not move until you merge or commit on it.

### Fast-forward and real merges

If `main` has not moved, a merge only slides the pointer. If both sides have commits, Git creates a merge commit with two parents. `git log --oneline --graph` shows which one you got.

### Conflicts

A conflict means both sides changed the same lines. The file contains `<<<<<<<`, `=======`, and `>>>>>>>`. You delete the markers and leave the content that should survive, then `git add` and commit. `git merge --abort` returns to the pre-merge state.

### What you do not do

Do not resolve a conflict by copying the whole file from one side when you have not read the other side. The point of this hour is to keep both intentions where they do not overlap.

## This hour

1. In the fundamentals repo, branch from `main`, change a line, and merge it back.
2. Change the same line on `main` and on a second branch so the next merge conflicts.
3. Resolve it, and show a graph with the merge commit.
4. Start another merge and abort it. Show that `git status` is clean afterward.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What moves when you commit on a branch?
2. When does a merge not create a new commit?
3. What do the three conflict markers mean?
4. What does `git merge --abort` restore?

## Resources

- [Git branching](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- Channel: Programming with Mosh

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
