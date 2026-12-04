# d09 — Git Fundamentals: Init, Commit, Status, Diff

| | |
| --- | --- |
| Session | 9 of 48 |
| Month | Month 1 |
| Week | Week 3 — Git & GitHub |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | Programming with Mosh |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d08 Package Managers, Services & SSH](../../week-02-networking-and-linux-administration/d08-packages-services-and-ssh/README.md) · [Next: d10 Branching, Merging & Resolving Conflicts](../d10-branching-merging-conflicts/README.md)

## Purpose

Git is the record of the change that every later pipeline will build. This hour is one repository, the three trees, and a commit you can explain.

## Outcomes

- Initialise a repository and name the branch you are on.
- Show what is untracked, what is staged, and what the last commit contains.
- Write a commit whose message says why the change exists.
- Use `git diff` and `git diff --staged` for two different comparisons.

## Study

### Three trees

The working tree is the files you edit. The index is what you have staged with `git add`. `HEAD` is the latest commit. `git status` tells you which tree a change is sitting in.

### The first commit

`git init -b main`, then `git add` the files that belong in the history, then `git commit`. Configure `user.name` and `user.email` on this repository when they are not set. Do not commit secrets, keys, or the Lab 01 sudoers file.

### Diff

`git diff` is working tree versus index. `git diff --staged` is index versus `HEAD`. `git log --oneline` is the history you just created.

### What stays out

A `.gitignore` for editor junk and virtualenvs belongs in the first commit of any project repo you start from week 4 onward.

## This hour

1. Create `~/labs/git-fundamentals`, initialise it, and make two commits. The second commit should correct something in the first.
2. After the second edit and before you stage it, record what `git status` and `git diff` show.
3. Stage one file only and show that `git diff --staged` and `git diff` disagree.
4. Write the object names of both commits in your notes.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does `git add` change, and what does it leave unchanged?
2. Which diff includes a line you have not staged?
3. Why is a commit message about the reason, not a list of filenames?
4. Name one class of file that must not enter this repository.

## Resources

- [Git reference](https://git-scm.com/docs)
- Channel: Programming with Mosh

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
