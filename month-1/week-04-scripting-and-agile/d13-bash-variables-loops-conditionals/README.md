# d13 — Bash Scripting: Variables, Loops & Conditionals

| | |
| --- | --- |
| Session | 13 of 48 |
| Month | Month 1 |
| Week | Week 4 — Scripting & Agile |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d12 Pull Requests, Code Review & Branching Strategies](../../week-03-git-and-github/d12-pull-requests-and-branching-strategies/README.md) · [Next: d14 Introduction to Python for Automation](../d14-python-for-automation/README.md)

## Purpose

Shell scripts are how a repeated host setup stops being a list of typed commands. This hour is variables, quoting, exit codes, and a script that fails when a command fails. The Lab 01 setup is the setup a later script will recreate; that script is not written yet.

## Outcomes

- Write a bash script with a shebang that takes one argument.
- Quote expansions so a space in a path does not split the command.
- Use `if` on an exit code and a `for` loop over a short list.
- Turn on `set -euo pipefail` and explain each flag.

## Study

### Shebang and mode

`#!/usr/bin/env bash` plus execute permission is what makes `./script.sh` work. This is the same execute bit as Lab 01's `hello.py`. The script's mode is still least privilege: `750` when a group must run it, never `777`.

### Data

Assign with `name=value` and no spaces around `=`. Expand with `"$name"`. Unquoted expansion splits on spaces. `$1` is the first argument. Check it is present before you use it.

### Control

`if command; then` tests the exit code, not the output. `$?` is the previous code. A `for` loop over users is how you will later create tester, developer, and devops without typing `useradd` three times.

### Fail closed

`set -e` exits on a failed command, `set -u` exits on an unset variable, `set -o pipefail` makes a pipeline fail if any stage fails. Without these, a script prints an error and keeps going.

## This hour

1. Write `~/labs/scripts/greet.sh` that prints its first argument and exits 2 when the argument is missing.
2. Loop over the three Lab 01 usernames and print them. Do not create or delete users in this drill.
3. Run the script once with `bash -x` and read the trace.
4. Record, for the future automation task, which Lab 01 steps are safe to repeat and which are not (`userdel` of tester is not).

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does `set -u` catch?
2. Why is `"$1"` safer than `$1`?
3. How do you test whether `useradd` succeeded without parsing its text?
4. Which Lab 01 step must a future script not repeat blindly?

## Resources

- [Bash manual](https://www.gnu.org/software/bash/manual/bash.html)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

Automating Lab 01 is the exercise planned for this week and for the Ansible week. It will be added to TASKS.md when it is written. Leave the lab users in place while you practice.
