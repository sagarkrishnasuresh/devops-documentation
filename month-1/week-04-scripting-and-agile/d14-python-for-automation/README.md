# d14 — Introduction to Python for Automation

| | |
| --- | --- |
| Session | 14 of 48 |
| Month | Month 1 |
| Week | Week 4 — Scripting & Agile |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | Programming with Mosh |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d13 Bash Scripting: Variables, Loops & Conditionals](../d13-bash-variables-loops-conditionals/README.md) · [Next: d15 SDLC Models & Where DevOps Fits In](../d15-sdlc-and-devops/README.md)

## Purpose

Python is the second automation language in this program. Lab 01 already required one executable Python file so the permission model was real. This hour is the language around that file: interpreter, arguments, and exit codes.

## Outcomes

- Run a file with a `python3` shebang and without typing `python3` on the command line.
- Read command-line arguments and return a non-zero exit code for bad input.
- Call another program with `subprocess` and check its return code.
- Keep Lab 01's `/opt/devops_lab/hello.py` working while you practice in `~/labs`.

## Study

### Interpreter

`#!/usr/bin/env python3` is the shebang Lab 01 used. The execute bit is a property of the file, taught on d04. This session is what the process does after the kernel starts Python.

### Arguments and exits

`sys.argv` is the argument list. `sys.exit(2)` is how an automation script refuses bad input. Printing an error to stderr (`file=sys.stderr`) keeps it separate from normal output that a pipeline might capture.

### Processes

`subprocess.run([...], check=True)` runs a command without a shell. A list of arguments avoids the quoting bugs of `shell=True`. Use it when a Python task needs `getent` or `systemctl`.

### Where the lab file sits

`/opt/devops_lab/hello.py` is owned by the lab group and is not your scratch file. Practice in `~/labs/python`. A later task may extend the lab script; until that task is written, do not rewrite it in place.

## This hour

1. Write `~/labs/python/args.py` that prints every argument and exits 2 when none were given.
2. Make it executable for you only and run it as `./args.py` from that directory.
3. Add a call to `getent passwd devops` via `subprocess` and print the return code. Do not modify accounts.
4. Re-run `/opt/devops_lab/hello.py` as devops and confirm the lab file still prints its original line.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does the shebang select, and what does the execute bit select?
2. Why prefer `subprocess` argument lists over `shell=True`?
3. Where should a failing check print, stdout or stderr?
4. Why is `~/labs/python` the practice directory instead of `/opt/devops_lab`?

## Resources

- [Python tutorial](https://docs.python.org/3/tutorial/)
- [subprocess](https://docs.python.org/3/library/subprocess.html)
- Channel: Programming with Mosh

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

Lab 01 already asks for hello.py during the permissions lesson. Further Python exercises will be added here with this lesson.
