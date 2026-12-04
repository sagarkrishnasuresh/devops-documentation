# d11 — Remote Repositories & GitHub Basics

| | |
| --- | --- |
| Session | 11 of 48 |
| Month | Month 1 |
| Week | Week 3 — Git & GitHub |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d10 Branching, Merging & Resolving Conflicts](../d10-branching-merging-conflicts/README.md) · [Next: d12 Pull Requests, Code Review & Branching Strategies](../d12-pull-requests-and-branching-strategies/README.md)

## Purpose

A remote is a copy of the repository on another machine. This hour connects your lab repo to GitHub and separates fetch from pull.

## Outcomes

- Add `origin` and explain the URL you chose.
- Push a branch and see it on GitHub.
- Fetch without merging, then say how that differs from pull.
- Clone the same repository into a second directory and show that both share history.

## Study

### Remotes

`git remote -v` lists fetch and push URLs. `origin` is the conventional name, not a special remote. SSH URLs use the key from d08. HTTPS URLs use a credential helper. Do not put a token in the remote URL.

### Push

`git push -u origin main` uploads the commits and sets the upstream. Later `git push` uses that upstream. A rejected push means the remote has commits you do not; you fetch and integrate before you push again.

### Fetch and pull

`git fetch` updates remote-tracking branches such as `origin/main` and does not touch your files. `git pull` fetches and then merges or rebases. On a shared branch, know which of those two you just ran.

### Clone

`git clone` copies history and checks out the default branch. It is the way a second machine, or your partner, starts from your work.

## This hour

1. Create an empty GitHub repository and push the fundamentals repo to it.
2. Change a file on GitHub, fetch, and show that your working tree did not change until you merged.
3. Clone the repository into `/tmp` and compare `git log --oneline` in both copies.
4. Confirm no secret from Lab 01 is in `git log -p`.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does `git fetch` refuse to change?
2. What extra step does `git pull` take?
3. What is `origin/main`?
4. Why is a personal access token in a remote URL a bad idea?

## Resources

- [GitHub docs, about remotes](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
